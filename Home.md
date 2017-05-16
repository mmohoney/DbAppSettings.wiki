Welcome to the DbAppSettings wiki!

### Table of Contents
- [Release Notes](#release-notes)
- [Requirements](#requirements)
- [Setup](#setup)

### Release Notes
| Version    | Notes | Supported|
| ----------:|------:|---------:|
| 0.x.x      |Initial version and concept| No |
| 1.0.2-b    |*Breaking changes - Major refactor of logic. See notes below.| Yes |
| 1.0.3-b    |Added new way of fetching normal Settings.settings with DAL updates.| Yes |

- 1.0.2-b
    - Lazy Load cache mechanism added
    - Breaking changes
        - `IDbAppSettingDao` renamed to `IRetrieveAllSettingDao`
        - `DbAppSettingManagerArguments` renamed to `RetrieveAllManagerArguments` and moved to `DbAppSettings.Model.Service.CacheManager.Arguments`
        - v0.x.x depreciated 
        - [[Setup v1.x]] has been reworked for new v1.x
- 1.0.3-b
    - Added new way of fetching C# default Settings.settings. Syntax as follows:
        - `DbAppSetting.GetValue(() => Settings.Default.BoolSetting)`    
        - Uses namespace `System.Linq.Expressions`
    - Will realize DAL updates as concrete class `DbAppSetting` does
    - Save if not exists available as well following standard `ISaveNewSettingDao` implementation 

### Requirements
Microsoft `.Net 4.5.2` or greater

### Setup
Visit the [[Setup v1.x]] page