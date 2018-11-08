[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ How it Works \ **Basic Usage**

### Verbosity Levels

KissLog [ILogger](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ILogger) exposes the most of the common logging levels used in an application.

Verbosity levels have been inspired from [AspNetCore Logging Documentation](http://vibrantcode.com/AspNetDocsPreview/fundamentals/logging.html#logging-verbosity-levels)

| Level  | Usage |
| :--- | :--- |
| Trace  | `_logger.Trace("Database connection opened");`  |
| Debug  | `_logger.Debug("Two factor authentication started");`  |
| Information  | `_logger.Info($"Recover password email sent for email {emailAddress}");`  |
| Warning  | `_logger.Warn($"Cache entry for {key} was not found");`  |
| Error  | `_logger.Error($"User with Id = {userId} was not found");` <br> `_logger.Error(ex);`  |
| Critical  | `_logger.Critical("There is not enough space on the disk. Save failed.");`  |

When a Log message is created, source file, method name and line number are automatically captured.

Example:

```C
MyApplication.Services.ProductsService.cs CreateProduct : 17
[Info] Product inserted in database

MyApplication.Services.ProductsService.cs CreateProduct : 21
[Info] Sending confirmation email to user demo@example.com

MyApplication.Services.ProductsService.cs CreateProduct : 25
[Info] Confirmation email successfully sent
```

### Log arguments

Each log method accepts different parameter values.

| Parameter  | Usage |
| :--- | :--- |
| `string`  | `_logger.Info("String value");`  |
| `object`  | `_logger.Info(new { Id = 10, Price = 100.4M, Name = "Product 1" });` <br><br> Parameters are serialized using `Newtonsoft.Json.JsonConvert.SerializeObject`|
| `System.Exception`  | `_logger.Error(ex);` <br><br> `ex.InnerException` and `ex.GetBaseException()` are automatically logged as well  |
| `Args`  | `_logger.Info(new Args("String value", product, ex));` <br><br> Logs all the arguments in one message, applying for each parameter the specific formatter.  |

### Usage Example

```csharp
using KissLog;

public class MyService
{
    private readonly ILogger _logger;
    public MyService(ILogger logger)
    {
        _logger = logger;
    }
	
    public Bar()
    {
        _logger.Info("Info message");
		
        _logger.Debug(new { EmailAddress = "user@example.com" });
		
        _logger.Warn(new Args("Product price is too high", 100.6m));
		
        try
        {
            // code
        }
        catch(Exception ex)
        {
            _logger.Error(ex);
        }
    }
}
```

#### Related topics

- [Exceptions Handling](https://github.com/catalingavan/KissLog-net/wiki/Exceptions-Handling)
- [Log targets](https://github.com/catalingavan/KissLog-net/wiki/Listeners)
- [Requests Tracking](https://github.com/catalingavan/KissLog-net/wiki/Requests-Tracking)
- [Filtering Data](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data)