### Retrieve All (RA) Cache Mechanism Setup Steps
- [Data Access Layer (DAL)](#data-access-layer)
- [Initialization](#initialization) 
- [Advanced Initialization](#advanced-initialization)

### Data Access Layer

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

### Initialization
The inner workings of `DbAppSettings` must be initialized by invoking methods in the following class

```c#
public class DbAppSettingCacheManager
```

There are two methods that pertain to this cache mechanism.

```c#
public static void CreateAndIntialize(IRetrieveAllSettingDao retrieveAllSettingDao)
```
Provides the most basic initialization by providing the internal workings with just a DAL implementation. If no implementation is provided, a default implementation will be provided to the cache preventing any updates to the underlying values.


```c#
public static void CreateAndIntialize(ILazyLoadSettingDao lazyLoadSettingDao)
```
Provides a more advanced way of initializing the cache by allowing a set of parameters to be passed in. 


### Advanced Initialization
Another initialization method `CreateAndIntialize(DbAppSettingManagerArguments arguments)` can be called by passing in the argument `DbAppSettingManagerArguments`. This is a class that overrides default settings of the caching mechanism itself.

There is currently one mandatory property and two optional overrides.

1. `IDbAppSettingDao DbAppSettingDao { get; set; }` - An implementation of the data access layer must be provided.
2. `List<string> Applications { get; set; }` - If any applications are passed in. The SettingCache will only pull up to date values for the specified applications. 
3. `Func<int> CacheRefreshTimeoutMs { get; set; }` - Returns in milliseconds how long to wait before checking the data access layer for new values. Default is 5 seconds.
     