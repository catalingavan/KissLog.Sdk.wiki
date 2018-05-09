## KissLog.net

KissLog represents a lightweight, adaptive and straightforward solution to integrate logging and error handling in .NET applications.

Besides logging messages, KissLog automatically captures all the unhandled exceptions triggered by an application.

### Install instructions
* [AspNetCore](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)
* [AspNet Mvc](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.Mvc)
* [AspNet WebApi](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)

### Basic usage

```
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

### ILogger
> ILogger is the principal component used to store log messages, including exceptions.

In a web application (AspNet Mvc, WebApi, AspNetCore), the ILogger instance is created and shared per HttpRequest.
All the log messages captured for a particular request, are stored under this instance.

To access the instance of the ILogger, you use any of the following Factory methods, depending on what framework the application built.

* AspNet Core
```
ILogger logger = KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor);

logger.Debug("hello world");
```

* AspNet Mvc / AspNet WebApi
```
ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();

logger.Debug("hello world");
```

* Windows Services / Console applications
```
ILogger logger = KissLog.WindowsApplication.LoggerFactory.CreateLogger();

logger.Debug("hello world");
```

> KissLog can be easily integrated using IoC containers, and, in most of the situations, you won't need to create the ILogger instance manually.