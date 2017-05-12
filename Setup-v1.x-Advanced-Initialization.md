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