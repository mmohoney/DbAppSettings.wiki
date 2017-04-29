Below is a list of steps that must be completed in order to correctly use `DbAppSettings`

### Setup Steps
- [Data Access](#data-access)
- [Initialization](#initialization)

### Data Access
The public interface `IDbAppSettingDao` must be implemented in order to retrieve values from the data access layer. Implementation is left up to the caller. If no implementation is provided, a default implementation will be kicked back always providing the setting with the `InitialValue`.

- Create an implementation of `IDbAppSettingDao` - Represents the data access portion of the settings cache. This interfaces contains two methods listed below. These are the only two interactions needed with the data access.
    - `IEnumerable<DbAppSettingDto> GetAllDbAppSettings()` - Returns all settings from the database. Initially used to load all settings into the cache
    - `IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate)` - Returns all settings from the database that have changed since the last time a value w

`IDbAppSettingDao`
```c#
/// <summary>
/// Represents the data access portion of the settings cache. Needs to be implemented for data access
/// </summary>
public interface IDbAppSettingDao
{
    /// <summary>
    /// Returns all settings from the database. Initially used to load all settings into the cache
    /// </summary>
    /// <returns>all settings</returns>
    IEnumerable<DbAppSettingDto> GetAllDbAppSettings();

    /// <summary>
    /// Returns all settings from the database that have changed since the last time a value was retrieved
    /// </summary>
    /// <param name="latestDbAppSettingChangedDate"></param>
    /// <returns>all settings the have changed</returns>
    IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate);
}
```

### Initialization
In order to setup the inner workings of `DbAppSettings`, a cache manager initialization must be provided. This can be as simple as passing in the implementation for the interface `IDbAppSettingDao` above by calling `DbAppSettingCacheManager.CreateAndIntialize` or by providing arugments with the `DbAppSettingManagerArguments` class.

- The most basic initialization would be to call `DbAppSettingCacheManager.CreateAndIntialize()` and pass in the implementation of the `IDbAppSettingDao`. This will internally wire up all the necessary workings to provide up to date values from the data access layer.
    - `AppSettingCacheManager.CreateAndIntialize(new DummyDbAppSettingDao());`
- Another initialization method can be called that will take in the argument class `DbAppSettingManagerArguments` which exposes properties to override the default behavior of the cache.