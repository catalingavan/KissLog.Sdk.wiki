# What is KissLog.net?

KissLog represents a lightweight, adaptive and straightforward solution to integrate logging and error handling in .NET applications.

Besides logging messages, KissLog automatically captures all the unhandled exceptions triggered by an application.

## Install instructions
* [AspNetCore](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)
* [AspNet Mvc](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.Mvc)
* [AspNet WebApi](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)

## Basic usage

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

## ILogger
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

### Categorizing log messages

Depending on the situation, you may need to keep the log messages grouped by different categories.

In order to do this, you will simply have to specify the `categoryName` argument when creating an ILogger instance.
```
ILogger logger = LoggerFactory.GetInstance("Authentication");
logger.Debug("authentication specific messages");

ILogger logger = LoggerFactory.GetInstance("Billing");
logger.Debug("billing specific messages");
```

When an ILogger instance is created, it gets assigned a `categoryName` (defaults to "Default").

Calling factory method `LoggerFactory.GetInstance(categoryName)` multiple times, with the same `categoryName`, will return the same instance of ILogger.

All the log messages are stored per ILogger instance. Having multiple ILogger instances (with different `categoryName`), will keep the logs separately.

## Storing the data
> Ok, I log the messages, but, how do I see them?

In order to save the log messages, we will use `ILogListener` interface.

You can have any number of `listeners` for an application. All of them can be activated / deactivated on runtime, based on any criteria you may need.

There are already some build-in `listeners` which allows you to save the log messages to:

* **Text Files**
```
new LocalTextFileListener()
```
* **KissLog.net** cloud or on-premisses
```
new KissLogApiListener()
```

### ILogListener
> ILogListener is the component which allows you to create any persisting implementation for the log messages

```
namespace KissLog
{
    public interface ILogListener
    {
        int MinimumResponseHttpStatusCode { get; }

        LogLevel MinimumLogMessageLevel { get; }

        LogListenerParser Parser { get; }

        void OnFlush(FlushLogArgs args);
    }
}
```

### Registering ILogListener
> Listeners are registered using `KissLogConfiguration` container.

> Listeners are automatically "notified" at the end of each Http Request, and they receive all the log messages captured for that request

In **Global.asax** for AspNet Mvc / AspNet WebApi
```
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        // register listeners
        KissLogConfiguration.Listeners.Add(new LocalTextFileListener());
        KissLogConfiguration.Listeners.Add(new KissLogApiListener());
    }
}
```

In **Startup.cs** for AspNetCore
```
public class Startup
{
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        app.UseMvc(routes =>
        {
            routes.MapRoute(
                name: "default",
                template: "{controller=Home}/{action=Index}/{id?}");
        });
		
        // register listeners
        KissLogConfiguration.Listeners.Add(new LocalTextFileListener());
        KissLogConfiguration.Listeners.Add(new KissLogApiListener());
    }
}
```