KissLog saves the logs by using log listeners.

Log listeners are registered at Application startup, using `KissLogConfiguration.Listeners` container.

An application can use any number of log listeners.

Example of registering log listeners:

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

## How it works

KissLog notifies the log listeners on three events:

1. At the beggining of the HTTP request

2. Each time a log message is created

3. At the end of the HTTP request

## Built-in log listeners

KissLog comes with several built-in log listeners:

### [KissLogApiListener](KissLogApiListener)

This listener saves the logs to KissLog.net / on-premises server.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(
        ConfigurationManager.AppSettings["KissLog.OrganizationId"],
        ConfigurationManager.AppSettings["KissLog.ApplicationId"])
    ));
}
```

### [LocalTextFileListener](LocalTextFileListener)

This listener saves the logs to local text files.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        FlushTrigger = FlushTrigger.OnFlush // OnFlush | OnMessage
    });
}
```

### [NLogTargetListener](NLogTargetListener)

This listener saves the logs to the NLog targets defined in NLog.config.

This is useful when you want to use both KissLog.net and NLog targets in the same application.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new NLogTargetListener());
}
```

## Creating custom listeners

Custom log listeners can be created by implementing the [ILogListener](ILogListener) interface.

```csharp
public interface ILogListener
{
    int MinimumResponseHttpStatusCode { get; }
    LogLevel MinimumLogMessageLevel { get; }
    LogListenerParser Parser { get; }

    // is triggered at the beggining of the HTTP request
    void OnBeginRequest(HttpRequest httpRequest, ILogger logger);

    // is triggered each time a log message is created
    void OnMessage(LogMessage message, ILogger logger);

    // is triggered at the end of the HTTP request
    void OnFlush(FlushLogArgs args, ILogger logger);
}
```

The persistance logic can be implemented by any of these three events.

For example, a **TextLogListener** can write the logs as soon as they get created, by using the `void OnMessage(LogMessage message)` event.

An **SqlLogListener** can write the logs only at the end of the HTTP request, by using the `void OnFlush(FlushLogArgs args)`, therefore reducing the database overhead.

### Custom example

Below we created a custom log listener which writes the logs to the `Debug` console.

```csharp
public class DebugOutputListener : ILogListener
{
    public int MinimumResponseHttpStatusCode { get; set; } = 0;
    public LogLevel MinimumLogMessageLevel { get; set; } = LogLevel.Trace;
    public LogListenerParser Parser { get; set; } = new LogListenerParser();

    public void OnBeginRequest(HttpRequest httpRequest, ILogger logger)
    {
        Debug.WriteLine($"{httpRequest.HttpMethod.ToUpper()} {httpRequest.Url.PathAndQuery}");
    }

    public void OnMessage(LogMessage message, ILogger logger)
    {
        Debug.WriteLine($"{message.LogLevel} {message.Message}");
    }

    public void OnFlush(FlushLogArgs args, ILogger logger)
    {
        HttpRequest request = args.WebProperties.Request;
        HttpResponse response = args.WebProperties.Response;

        int httpStatusCode = (int)response.HttpStatusCode;
        string duration = (response.EndDateTime - request.StartDateTime).TotalMilliseconds;

        Debug.WriteLine($"{httpStatusCode} Duration: {duration}ms");
    }
}
```

Registering the custom log listener:

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new DebugOutputListener());
}
```

Please check the custom [MongoDbListener](Custom-MongoDbListener) for a more complex example.

---

Related references

- [KissLogApiListener](KissLogApiListener) - saves the logs to KissLog.net cloud / on-premises
- [LocalTextFileListener](LocalTextFileListener) - saves the logs on local text files
- [Custom output](Custom-output) - create custom log listeners
- [ILogListener](ILogListener) - component used by KissLog to save the logs
