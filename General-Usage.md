This guide will introduce you to the concepts of using `DbAppSettings`. `DbAppSettings` provides a simple and effective way at updating settings inside the application without triggering a recycle or restart of the application. 

### Table of Contents
- [Release Notes](#release-notes)
- [Requirements](#requirements)
- [Threads and Tasks](#threads-and-tasks)
- [Exception Handling](#exception-handling)
- [Setup](#setup)
- [Quick Examples](#quick-examples)

### Release Notes
Release notes will be made available after each version is published. Take time to read any breaking changes, updates or general enhancements to the code base. If any known issues are released, there will be a section defined for these.

### Requirements
Microsoft `.Net 4.5.2` or greater

### Threads And Tasks
_Background Watch Task_  - Task for monitoring the data access layer for changes. Runs indefinitely after initialization. 

### Setup
- Create an implementation of `IDbAppSettingDao` - Represents the data access portion of the settings cache. This interfaces contains two methods listed below. These are the only two interactions needed with the data access.
    - `IEnumerable<DbAppSettingDto> GetAllDbAppSettings()` - Returns all settings from the database. Initially used to load all settings into the cache
    - `IEnumerable<DbAppSettingDto> GetChangedDbAppSettings(DateTime? latestDbAppSettingChangedDate)` - Returns all settings from the database that have changed since the last time a value was retrieved

### Exception Handling
TODO - Argument will be made public to allow passing in a `func` to allow handling of an exception.

### Quick Examples
- `IDbAppSettingDao` 

- Get up to date value:
