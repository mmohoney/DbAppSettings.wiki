The following steps must be completed in order to use `DbAppSettings`. 

### Setup Steps
- [Cache Mechanism](#cache-mechanism)
- [Data Access](#data-access)
- [Initialization](#initialization)
- [Create Settings](#create-settings)
- [Usage Example](#usage-example)
- [Advanced Initialization](#advanced-initialization)

### Cache Mechanism
There are two cache mechanisms two choose from currently. This guide will walk through each setup in each section.

1. Retrieve All (RA) settings from the DAL on initialization
2. Lazy Load (LL) each setting from the DAL when invoked for the first time

### Data Access Layer (DAL)
1. **Retrieve All (RA)**

    Import the following using statement and create a class to implement the below interface

    ```c#
    using DbAppSettings.Model.DataAccess.Interfaces;
    ```
    ```c#
    public interface IRetrieveAllSettingDao
    ```

    This interfaces contains two methods to implement however the caller decides.

    ```c#
    IEnumerable<DbAppSettingDto> GetAllDbAppSettings();
    ```

    Should return all settings that are consumed by your application. This will be called on cache initialization to load the cache.

    ```c#
    IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate);
    ```
    Should return any settings that have changed since the supplied argument, `latestDbAppSettingChangedDate`. The cache will use these values to update any values it previously had stored.

2. **Lazy Load (LL)**

    Import the following using statement and create a class to implement the below interface

    ```c#
    using DbAppSettings.Model.DataAccess.Interfaces;
    ```
    ```c#
    public interface ILazyLoadSettingDao
    ```

    This interfaces contains two methods to implement however the caller decides. 

    The first,
    ```c#
    DbAppSettingDto GetDbAppSetting(DbAppSettingDto dbAppSettingDto);
    ```
    Should return the DAL dto for the argument, `dbAppSettingDto`. Implementation should use the property `Key` to retrieve the correct setting.

    The second (just as in RA),
    ```c#
    IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate);
    ```
    Should return any settings that have changed since the supplied argument, `latestDbAppSettingChangedDate`. The cache will use these values to update any values it previously had stored.

### Initialization
The inner workings of `DbAppSettings` must be initialized by invoking methods in the following class

    ```c#
    public class DbAppSettingCacheManager
    ```

There are currently four exposed methods to initialize the settings cache. Two pertain to RA and two pertain to LL.

1. **Retrieve All (RA)**

    The first,
    ```c#
    public static void CreateAndIntialize(IRetrieveAllSettingDao retrieveAllSettingDao)
    ```
    Provides the most basic initialization by providing the internal workings with just a DAL implementation. If no implementation is provided, a default implementation will be provided to the cache preventing any updates to the underlying values.

    The second, 
    ```c#
    public static void CreateAndIntialize(ILazyLoadSettingDao lazyLoadSettingDao)
    ```
    Provides a more advanced way of initializing the cache by allowing a set of parameters to be passed in. 
     

2. **Lazy Load (LL)**


 with the class `DbAppSettingCacheManager` ([DbAppSettingCacheManager]). The two methods listed below are provided to initialize the cache. 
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