Custom log listeners can be created by implementing the [ILogListener](ILogListener) interface.

Below we create `DebugOutputListener` which outputs the log messages to the `Debug` console.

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

We register the `DebugOutputListener` listener at Application startup

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new DebugOutputListener());
}
```

Please check the custom [MongoDbListener](Custom-MongoDbListener) for a more complex example.

---

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
- [KissLogApiListener](KissLogApiListener) - saves the logs to KissLog.net cloud / on-premises
- [LocalTextFileListener](LocalTextFileListener) - saves the logs on local text files
