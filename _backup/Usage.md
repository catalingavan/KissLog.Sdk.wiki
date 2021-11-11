**KissLog** NuGet package represents the core library used for logging.

[ILogger](ILogger) represents the principal component used to write log messages.

## Basic usage

```csharp
public void Foo(string productId, double price)
{
    ILogger logger = Logger.Factory.Get();

    logger.Debug($"Foo begin with args: {productId}, {price}");
}
```

## Create instance

### For Web applications (.NET Core, AspNet MVC, AspNet WebApi)

Use `Logger.Factory.Get()` factory method to receive an instance of the [ILogger](ILogger).

Calling this method multiple times reuturns the same instance of [ILogger](ILogger).

```csharp
public void Foo()
{
    ILogger logger = Logger.Factory.Get();
}
```

### For Windows / Console applications

Create and flush the logger manually.

```csharp
static void Main(string[] args)
{
    ILogger logger = new Logger(url: "Main");

    // execute Main

    Logger.NotifyListeners(logger);
}
```

## Register the listeners

[ILogListener](ILogListener) represents the component used by KissLog to save the logs.

Listeners are registered at application startup using the `KissLogConfiguration.Listeners` container.

```csharp
protected void Application_Start()
{
    // KissLog.net cloud listener
    KissLogConfiguration.Listeners.Add(new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(
        ConfigurationManager.AppSettings["KissLog.OrganizationId"],
        ConfigurationManager.AppSettings["KissLog.ApplicationId"])
    ));

    // NLog listener -> send all the KissLog logs to NLog targets
    KissLogConfiguration.Listeners.Add(new NLogTargetListener());
}
```

KissLog listeners are triggered automatically on three separate events: **OnBeginRequest**, **OnMessage** and **OnFlush**.

## Configuration

Additional configuration options ara available using the [KissLogConfiguration.Options](Configuration) options.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Options
        .AppendExceptionDetails((Exception ex) =>
        {
            // log EntityFramework validation errors
            if (ex is DbEntityValidationException dbException)
            {
                StringBuilder sb = new StringBuilder();
                sb.AppendLine("DbEntityValidationException:");

                foreach (var error in dbException.EntityValidationErrors.SelectMany(p => p.ValidationErrors))
                {
                    sb.AppendLine($"Field: {error.PropertyName}, Error: {error.ErrorMessage}");
                }

                return sb.ToString();
            }

            return null;
        });
}
```

## Log files

[ILogger](ILogger) exposes methods which allows developers to save raw data as files.

```csharp
public void Foo()
{
    ILogger logger = Logger.Factory.Get();

    string path = @"C:\Files\Invoice-16-11-2017.pdf";
    logger.LogFile(path, "Invoice.pdf");
}
```

---

Related references

* [Logs output](Logs-Output) - how KissLog is saving the logs
* [Configuration](Configuration) - KissLog configuration