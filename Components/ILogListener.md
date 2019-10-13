```csharp
namespace KissLog
{
    public interface ILogListener
    {
        int MinimumResponseHttpStatusCode { get; }
        LogLevel MinimumLogMessageLevel { get; }
        LogListenerParser Parser { get; }

        void OnBeginRequest(HttpRequest httpRequest, ILogger logger);
        void OnMessage(LogMessage message, ILogger logger);
        void OnFlush(FlushLogArgs args, ILogger logger);
    }
}
```

**ILogListener** represents the component used by KissLog to save the logs.

All the KissLog listeners are implementing this interface.

## Methods

### void OnBeginRequest(HttpRequest httpRequest, ILogger logger)

This method is triggered at the beggining of the HTTP request.

[HttpRequest](HttpRequest) argument contains all the HTTP request properties, including: DateTime, Url, QueryString, FormData etc.

### void OnMessage(LogMessage message, ILogger logger)

This method is triggered each time a log message is created.

### void OnFlush(FlushLogArgs args, ILogger logger)

This method is triggered at the end of the HTTP request.

[FlushLogArgs](FlushLogArgs) argument contains all the information captured by KissLog, including: Request, Response, log messages

## Properties

### int MinimumResponseHttpStatusCode

By setting this property, the log listener will activate only if the specified condition is met.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // capture only Response.StatusCode >= 400
        MinimumResponseHttpStatusCode = 400
    });
}
```

### LogLevel MinimumLogMessageLevel

By setting this property, the log listener will save only the messages of which log level criteria is met.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // capture only Warning, Error and Critical messages
        MinimumLogMessageLevel = LogLevel.Warning
    });
}
```

### LogListenerParser Parser

This property allows for more configuration when registering the log listeners.

For example, you can extend the default `LogListenerParser` to ignore the **OK "/api/healthCheck"** requests.

```csharp
public class MyLogListenerParser : LogListenerParser
{
    public override bool ShouldLog(FlushLogArgs args, ILogListener logListener)
    {
        HttpRequest request = args.WebProperties.Request;
        HttpResponse response = args.WebProperties.Response;

        string url = request.Url.LocalPath;
        int httpStatusCode = (int)response.HttpStatusCode;

        if(string.Compare(url, "/api/healthCheck", true) == 0 && httpStatusCode == 200)
        {
            return false;
        }

        return base.ShouldLog(args, logListener);
    }
}
```

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        Parser = new MyLogListenerParser()
    });
}
```

---

Related references

- [Logs output](Logs-Output)
- [Usage](Usage)
- [Configuration](Configuration) - KissLog configuration
- [LogListenerParser](LogListenerParser) - component used to determine if a request should be logged or not
