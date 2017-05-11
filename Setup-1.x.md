### Setup Steps
- [Cache Mechanism](#cache-mechanism)
- [Create Settings](#create-settings)
- [Using Settings Sample App](#using-settings)

### Cache Mechanism
`DbAppSettings` uses a cache to store up to date values from the DAL. The different caching mechanisms are listed below:

1. Retrieve All (RA) settings from the DAL on initialization 
    - Follow the DAL and Initialization setup here: [[Setup 1.x Retrieve All]]
2. Lazy Load (LL) each setting from the DAL when invoked for the first time
    - Follow the DAL and Initialization setup here: [[Setup 1.x Lazy Load]]

### Create Settings
After you have chosen a cache mechanism and completed the step above, the next step is to create settings.

To keep it consistent with the .Net `Settings.settings` file follow these general rules:
1. Create a class to house all the assembly's settings 
2. Place this in the assembly's Properties folder. 

Each setting must extend the class `DbAppSetting<T, TValueType>`. This base class allows settings to realize updates from the DAL through the static property `Value`. 
- `T` is the implementation of itself to force a parameterless constructor.
- `TValueType` is the type of setting. Ex: int, bool, string, object, etc...
- `InitialValue` is an abstract value that must be provided when implementing the setting. This will always provide a fallback value to the caller if an up to date DAL value cannot be provided.

Import the following namespace to create settings:
```c#
using DbAppSettings.Model.Domain;
```

Example class:
```c#
namespace DbAppSettings.Test.Properties
{
    public class MySettingsClass    //Does not need to be declared here
    {
        public int PropertyOne => 1;
        public string PropertyTwo => "Settings are fun.";
    }

    public class DbAppSettingsTestSettings
    {
        public class EnableLogging : DbAppSetting<EnableLogging, bool> { public override bool InitialValue => false; }
        public class MyCustomObjectSetting : DbAppSetting<MyCustomObjectSetting, MySettingsClass> { public override MySettingsClass InitialValue => new MySettingsClass(); }
    }
}
```

### Using Settings
At this point setup should be completed. Below are 3 steps you can copy and paste to get up and running within a few seconds to demonstrate how easy it is to use `DbAppSettings`. In this example we will use the Lazy Load cache mechanism.

1. Provide a sample setting
```c#
public class DebugConsoleSettings
{
    public class EnableLogging : DbAppSetting<EnableLogging, bool> { public override bool InitialValue => false; }
}
```

2. Create a simple Lazy Load implementation of the interface `ILazyLoadSettingDao`. Note this will house a static setting object representing a DAL.

```c#
public class MyImplLazyLoadSettingDao : ILazyLoadSettingDao
{
    public static readonly DbAppSettingDto Setting = new DebugConsoleSettings.EnableLogging().ToDto();

    public MyImplLazyLoadSettingDao()
    {
        Setting.Value = true.ToString();    //Initially set to true in DAL
    }

    public DbAppSettingDto GetDbAppSetting(DbAppSettingDto dbAppSettingDto)
    {
        return Setting;
    }

    public IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate)
    {
        return new List<DbAppSettingDto>{ Setting };
    }
}
```

3. Initialize `DbAppSettingCacheManager` with your implementation above and use the setting (code detailed below).
```c#
DbAppSettingCacheManager.CreateAndIntialize(new MyImplLazyLoadSettingDao());
```

That is it! Run the below sample program to see real time value changes.
```c#
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine($"Setting default value: { new DebugConsoleSettings.EnableLogging().InitialValue }");

        //Intialize the cache and our DAL
        DbAppSettingCacheManager.CreateAndIntialize(new MyImplLazyLoadSettingDao());

        Console.WriteLine($"Setting value: { new DebugConsoleSettings.EnableLogging().InstanceValue }");

        //Update the DAL value and wait until the cache is refreshed
        MyImplLazyLoadSettingDao.Setting.Value = false.ToString();
        SpinWait.SpinUntil(() => !DebugConsoleSettings.EnableLogging.Value);

        Console.WriteLine($"Setting value: { new DebugConsoleSettings.EnableLogging().InstanceValue }");

        Console.WriteLine("Done...");
        Console.ReadLine();
    }
}

/*
Setting default value: False
Setting value: True
Setting value: False
Done...
*/
```