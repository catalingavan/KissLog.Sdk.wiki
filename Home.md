**Home**

# KissLog.Net Wiki

This Wiki contains information and examples of how to use KissLog logging framework.

[View sample applications](https://github.com/catalingavan/KissLog-net-samples)

<br>

**Basic Usage**

| Level  | Usage |
| :--- | :--- |
| Trace  | `_logger.Trace("Database connection opened");`  |
| Debug  | `_logger.Debug("Two factor authentication started");`  |
| Information  | `_logger.Info($"Recover password email sent for email {emailAddress}");`  |
| Warning  | `_logger.Warn($"Cache entry for {key} was not found");`  |
| Error  | `_logger.Error($"User with Id = {userId} was not found");` <br> `_logger.Error(ex);`  |
| Critical  | `_logger.Critical("There is not enough space on the disk. Save failed.");`  |

Check the documentation:

- [Install Instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-Instructions)
- [IoC](https://github.com/catalingavan/KissLog-net/wiki/IoC)
- How It Works
  - [Basic Usage](https://github.com/catalingavan/KissLog-net/wiki/Basic-Usage)
  - [Exceptions Handling](https://github.com/catalingavan/KissLog-net/wiki/Exceptions-Handling)
  - [Requests Tracking](https://github.com/catalingavan/KissLog-net/wiki/Requests-Tracking)
  - [Listeners](https://github.com/catalingavan/KissLog-net/wiki/Listeners)
  - [Filtering Data](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data)