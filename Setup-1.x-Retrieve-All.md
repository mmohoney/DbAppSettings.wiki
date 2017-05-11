The following steps must be completed in order to use `DbAppSettings`.

### Setup Steps
- [Cache Mechanism](#cache-mechanism)
- [Data Access](#data-access-layer)
- [Initialization](#initialization) 
- [Create Settings](#create-settings)
- [Usage Example](#usage-example)
- [Advanced Initialization](#advanced-initialization)

### Cache Mechanism
Retrieve All (RA) settings from the DAL on initialization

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
     