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

The interface contains two methods for the caller to implement below:

1. The first, should return all settings that are consumed by your application. This will be called on cache initialization to load the cache.
    ```c#
    IEnumerable<DbAppSettingDto> GetAllDbAppSettings();
    ```
   
2. Should return any settings that have changed since the supplied argument, `latestDbAppSettingChangedDate`. The cache will use these values to update any values it previously had stored.
    ```c#
    IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate);
    ```

### Initialization
The inner workings of `DbAppSettings` must be initialized by invoking methods in the following class

```c#
public class DbAppSettingCacheManager
```

There are two methods that pertain to this cache mechanism listed below:

1. The first, is the most basic which just provides the cache with an implementation of the DAL. If null is passed in, a default implementation will be provided to the cache preventing any updates to the underlying values.
    ```c#
    public static void CreateAndIntialize(IRetrieveAllSettingDao retrieveAllSettingDao)
    ```

2. The second, provides a more advanced way of initializing the cache by allowing a set of parameters to be passed in. This is detailed in the below section.
    ```c#
    public static void CreateAndIntialize(RetrieveAllManagerArguments retrieveAllManagerArguments)
    ```

### Advanced Initialization
By providing the class `RetrieveAllManagerArguments ` to the initialization method above, you can provide additional logic to the cache.

Listed below are what can be provided:
1. By default the cache will poll the DAL every 5 second to ask for any changed settings. By providing a `Func<TimeSpan>` the cache will poll the DAL by this value.
    ```c#
    public Func<TimeSpan> CacheRefreshTimeout { get; set; }
    ```

2. Functionality has been added to save a new setting if it does not exist in the DAL. This may be a new setting that was added in the app but never inserted into the DAL. By provided an implementation to the interface `ISaveNewSettingDao` the cache will `lock` when it finds a setting that does not exist and insert it into the DAL.
    ```c#
    public ISaveNewSettingDao SaveNewSettingDao { get; set; }
    ```
Import the following using statement and create a class to implement the below interface
```c#
using DbAppSettings.Model.DataAccess.Interfaces;
```
```c#
public interface ISaveNewSettingDao
```
     
The interface contains one method for the caller to implement below:

1. This method should be an insert statement that will insert the argument `DbAppSettingDto` into the DAL.
    ```c#
    void SaveNewSettingIfNotExists(DbAppSettingDto dbAppSettingDto);
    ```