Below is a list of steps that must be completed in order to correctly use `DbAppSettings`

### Setup Steps
- [Data Access](#data-access)
- [Initialization](#initialization)

### Data Access
The public interface `IDbAppSettingDao` ([IDbAppSettingDao]) must be implemented in order to retrieve values from the data access layer. If no implementation is provided, a default implementation will be kicked back always providing the setting with the `InitialValue`. This interfaces contains two methods listed below. These are the only two interactions needed with the data access.

- `IEnumerable<DbAppSettingDto> GetAllDbAppSettings()` 
    - Returns all settings from the database. Initially used to load all settings into the cache
- `IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate)` 
    - Returns all settings from the database that have changed since the last time a value 

### Initialization
The inner workings of `DbAppSettings` must be initialized with the class `DbAppSettingCacheManager` ([DbAppSettingCacheManager]). The two methods listed below are provided to initialize the cache. 
- `CreateAndIntialize(IDbAppSettingDao)`
    - Provides the most basic way of initializing the cache by providing the implementation of `IDbAppSettingDao`
- `CreateAndIntialize(DbAppSettingManagerArguments arguments)`
    - Provides a way of overriding default values by passing in arguments using the `DbAppSettingManagerArguments`

[IDbAppSettingDao]: https://github.com/mmohoney/DbAppSettings/blob/master/DbAppSettings/Source/DbAppSettings/Model/DataAccess/Interfaces/IDbAppSettingDao.cs
[DbAppSettingCacheManager]: https://github.com/mmohoney/DbAppSettings/blob/master/DbAppSettings/Source/DbAppSettings/DbAppSettingCacheManager.cs