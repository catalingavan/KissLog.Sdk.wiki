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

## Acquire logger instance

```csharp
public void Foo()
{
    ILogger logger = Logger.Factory.Get([string categoryName = "Default"]);
}
```

## Log files

ILogger exposes methods which allows developers to save raw data as files.

```csharp
public void Foo()
{
    ILogger logger = Logger.Factory.Get();

    string path = @"C:\Files\Invoice-16-11-2017.pdf";
    logger.LogFile(path, "Invoice.pdf");
}
```

## Register the listeners

[ILogListener](ILogListener) represents the component used by KissLog to save the logs.

An application can use any number of log listeners.

```csharp
protected void Application_Start()
{
    // KissLog.net cloud listener
    KissLogConfiguration.Listeners.Add(new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(
        ConfigurationManager.AppSettings["KissLog.OrganizationId"],
        ConfigurationManager.AppSettings["KissLog.ApplicationId"])
    ));

    // local text file listener
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        FlushTrigger = FlushTrigger.OnFlush
    });
}
```

### Configuration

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

---

Related references

- [Configuration](Configuration) - KissLog configuration
* [Logs output](Logs-Output) - saving the logs
* [ILogger](ILogger) - the component used to write log messages
