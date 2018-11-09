To create a custom logs output, developers will implement the [ILogListener ](ILogListener) interface.

A basic example of a custom log listener can look like this:

```csharp
public class MyCustomLogListener : ILogListener
{
    public int MinimumResponseHttpStatusCode { get; set; } = 0;
    public LogLevel MinimumLogMessageLevel { get; set; } = LogLevel.Trace;
    public LogListenerParser Parser { get; set; } = new LogListenerParser();

    public void OnFlush(FlushLogArgs args)
    {
        WebRequestProperties webRequest = args.WebRequestProperties;

        DateTime startDateTime = webRequest.StartDateTime;
        long durationInMs = (webRequest.EndDateTime - webRequest.StartDateTime).TotalMilliseconds;
        string userAgent = webRequest.UserAgent;
        string httpMethod = webRequest.HttpMethod;
        string absoluteUri = webRequest.AbsoluteUri;

        IEnumerable<LogMessage> logMessages = args.MessagesGroups.SelectMany(p => p.Messages).OrderBy(p => p.DateTime).ToList();

        // here goes the persistence logic
    }
}
```

Like all other listeners, `MyCustomLogListener` is registered on Application startup code.

Global.asax example:

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new MyCustomLogListener()
    {
        MinimumResponseHttpStatusCode = 200
    });
}
```

Please check [Custom MongoDb output](Custom-MongoDb-output) for a complete example.

---

### Related references

* [ILogListener](ILogListener) - component used to persist the logs
* [FlushLogArgs](FlushLogArgs) - holds all the information captured by KissLog for an Http Request