### Lazy Load (LL) Cache Mechanism Setup Steps
- [Data Access Layer (DAL)](#data-access-layer)
- [Initialization](#initialization) 
- [Advanced Initialization](#advanced-initialization)

### Data Access Layer

Import the following using statement and create a class to implement the below interface:

```c#
using DbAppSettings.Model.DataAccess.Interfaces;
```
```c#
public interface ILazyLoadSettingDao
```

The interface contains two methods for the caller to implement below:

1. The first, should return the DAL dto for the argument, `dbAppSettingDto`. Implementation should use the property `dbAppSettingDto.Key` to retrieve the correct setting.
    ```c#
    DbAppSettingDto GetDbAppSetting(DbAppSettingDto dbAppSettingDto);
    ```

2. Should return any settings that have changed since the supplied argument, `latestDbAppSettingChangedDate`. The cache will use these values to update any values it previously had stored.
    ```c#
    IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate);
    ```

### Initialization
The inner workings of `DbAppSettings` must be initialized by invoking methods in the following class:

```c#
public class DbAppSettingCacheManager
```

There are two methods that pertain to this cache mechanism listed below:

1. The first, is the most basic which just provides the cache with an implementation of the DAL. If null is passed in, a default implementation will be provided to the cache preventing any updates to the underlying values.
    ```c#
    public static void CreateAndIntialize(ILazyLoadSettingDao lazyLoadSettingDao)
    ```

2. The second, provides a more advanced way of initializing the cache by allowing a set of parameters to be passed in. This is detailed in the below section.
    ```c#
    public static void CreateAndIntialize(LazyLoadManagerArguments lazyLoadManagerArguments)
    ```

### Advanced Initialization
As this pertains to both cache mechanisms, please see [[Setup v1.x Advanced Initialization]]