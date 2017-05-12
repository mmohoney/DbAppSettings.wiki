Below is a list of steps that must be completed in order to correctly use `DbAppSettings`

### Setup Steps
- [Data Access](#data-access)
- [Initialization](#initialization)
- [Create Settings](#create-settings)
- [Usage Example](#usage-example)
- [Advanced Initialization](#advanced-initialization)

### Data Access
The public interface `IDbAppSettingDao` ([IDbAppSettingDao]) must be implemented in order to retrieve values from the data access layer. If no implementation is provided, a default implementation will always provide the setting with the `InitialValue`. This interface contains two methods listed below. These are the only two interactions needed with the data access.

- `IEnumerable<DbAppSettingDto> GetAllDbAppSettings()` 
    - Returns all settings from the database. Initially used to load all settings into the cache
- `IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate)` 
    - Returns all settings from the database that have changed since the last time a value was retrieved.

### Initialization
The inner workings of `DbAppSettings` must be initialized with the class `DbAppSettingCacheManager` ([DbAppSettingCacheManager]). The two methods listed below are provided to initialize the cache. 
- `CreateAndIntialize(IDbAppSettingDao)`
    - Provides the most basic way of initializing the cache by providing the implementation of `IDbAppSettingDao`
- `CreateAndIntialize(DbAppSettingManagerArguments arguments)`
    - Provides a way of overriding default values by passing in arguments using the `DbAppSettingManagerArguments`
    - See [Advanced Initialization](#advanced-initialization) for complete details

### Create Settings
To keep it consistent with the .Net Settings.settings file follow these general rules
1. Create a class to house all the assembly's settings 
2. Place this in the assembly's Properties folder. 

Each setting must extend the class `DbAppSetting<T, TValueType>`. This base class allows settings to realize updates from the data access layer through the property `Value`. 

Example:
```c#
public class EnableLogging : DbAppSetting<EnableLogging, bool> { public override bool InitialValue => false; }
```

- `EnableLogging` extends the base class `DbAppSetting<T, TValueType>` where `T` is itself an `TValueType` is the type of the provided value.
- `InitialValue` is an abstract value that must be implemented. This always provides a fallback value to the caller if an up to date value cannot be provided from the data access layer. 
- All settings should be housed in the class created in the above step

Example of multiple settings:
```c#
namespace DbAppSettings.Test.Mock
{
    public class DbAppSettingsTestSettings
    {
        public class EnableLogging : DbAppSetting<EnableLogging, bool> { public override bool InitialValue => false; }
        public class MySecondSetting : DbAppSetting<MySecondSetting, int> { public override int InitialValue => 1; }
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