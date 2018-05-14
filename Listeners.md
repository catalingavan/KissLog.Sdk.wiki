[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ How it Works \ **Listeners**

A Listener is the component which allows you to persist the [request information](https://github.com/catalingavan/KissLog-net/wiki/Requests-Tracking) and log messages.

There can be any number of Log targets defined for an application.

KissLog comes with two built-in log targets:

- [LocalTextFileListener](https://github.com/catalingavan/KissLog-net/wiki/Listeners-:-LocalTextFileListener), used to save log messages to Text files

![Text Log output](https://preview.ibb.co/nw9cad/3.png)

- [KissLogApiListener](https://github.com/catalingavan/KissLog-net/wiki/Listeners-:-KissLogApiListener), used to save log messages to Cloud

![Cloud output](https://preview.ibb.co/b7Styy/frame_2.png)

### Notifying Listeners

At the end of each `HttpRequest`, KissLog notifies all listeners to persist the data - this happens automatically.

A [Listener](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ILogListener) represents a class which persists the log messages to a storage location (Text File, Database, Cloud etc).

Each Listener, in particular, can be configured, at runtime, to:
- filter the requests based on the `Response.HttpStatusCode`
- filter the Log Messages based on the Verbosity Level
- filter the requests based on `Url`, `Response.Content-Type`, or any other specific use-case
- obfuscate, remove or modify the data before it gets persisted

### Registering Listeners

An application can have any number of `Listeners` configured.

Listeners are registered using `KissLogConfiguration.Listeners` container.

In **Global.asax** for AspNet Mvc / AspNet WebApi

```csharp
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

```csharp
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

### Notifying Listeners Manually

By default, Listeners are triggered automatically at the end of `HttpRequest`. This helps improving performance, by avoiding multiple IO / Database / REST operations.

In Windows Services / Console Applications, where there is no `HttpRequest`, the Listeners are not triggered automatically.

If you want to trigger the Listeners manually, you can use the following method:

`Logger.NotifyListeners(logger);`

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
	
        // notifies the Listeners
        Logger.NotifyListeners(_logger);
    }
}
```

Each time Listeners are notified, the `ILogger` instance resets the Log messages captured.

> For a Web application, we suggest you do not trigger the Listeners manually.