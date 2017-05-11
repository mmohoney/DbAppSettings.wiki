The following steps must be completed in order to use `DbAppSettings`. 

### Setup Steps
- [Cache Mechanism](#cache-mechanism)
- [Create Settings](#create-settings)
- [Usage Example](#usage-example)
- [Advanced Initialization](#advanced-initialization)

### Cache Mechanism
`DbAppSettings` uses a cache to store up to date values from the DAL. The two mechanisms are different in how they interact with the DAL but accessing settings regardless of the mechanism remains the same.

1. Retrieve All (RA) settings from the DAL on initialization 
    - Follow the DAL and Initialization setup here: [[Setup 1.x Retrieve All]]
2. Lazy Load (LL) each setting from the DAL when invoked for the first time
    - Follow the DAL and Initialization setup here: [[Setup 1.x Lazy Load]]

### Create Settings
To keep it consistent with the .Net Settings.settings file follow these general rules
1. Create a class to house all the assembly's settings 
2. Place this in the assembly's Properties folder. 

Each setting must extend the class `DbAppSetting<T, TValueType>`. This base class allows settings to realize updates from the DAL through the static property `Value`. 
- `T` is the implementation of itself to force a parameterless constructor
- `TValueType` is the type of setting. Ex: int, bool, string, object, etc...
- `InitialValue` is an abstract value that must be provided when implementing the setting. This will always provide a fallback value to the caller if an up to date DAL value cannot be provided.

Example:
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

### Usage Example
That is it, setup has been completed. To retrieve the value use the following:

`DbAppSettingsTestSettings.EnableLogging.Value` This will provide the up to date value (if available) from the data access layer OR the default value passed in `InitialValue`.

Example:
```c#
if (DbAppSettingsTestSettings.EnableLogging.Value)
{
    MyLogger.Log("Test");
}
```

### Advanced Initialization
Another initialization method `CreateAndIntialize(DbAppSettingManagerArguments arguments)` can be called by passing in the argument `DbAppSettingManagerArguments`. This is a class that overrides default settings of the caching mechanism itself.

There is currently one mandatory property and two optional overrides.

1. `IDbAppSettingDao DbAppSettingDao { get; set; }` - An implementation of the data access layer must be provided.
2. `List<string> Applications { get; set; }` - If any applications are passed in. The SettingCache will only pull up to date values for the specified applications. 
3. `Func<int> CacheRefreshTimeoutMs { get; set; }` - Returns in milliseconds how long to wait before checking the data access layer for new values. Default is 5 seconds.

[IDbAppSettingDao]: https://github.com/mmohoney/DbAppSettings/blob/master/DbAppSettings/Source/DbAppSettings/Model/DataAccess/Interfaces/IDbAppSettingDao.cs
[DbAppSettingCacheManager]: https://github.com/mmohoney/DbAppSettings/blob/master/DbAppSettings/Source/DbAppSettings/DbAppSettingCacheManager.cs