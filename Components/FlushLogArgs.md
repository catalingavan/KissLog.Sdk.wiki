```csharp
namespace KissLog.FlushArgs
{
    public class FlushLogArgs
    {
        public bool IsCreatedByHttpRequest { get; set; }
        public WebProperties WebProperties { get; set; }
        public IEnumerable<LogMessagesGroup> MessagesGroups { get; set; }
        public IEnumerable<CapturedException> CapturedExceptions { get; set; }
        public IEnumerable<LoggerFile> Files { get; set; }
        public IEnumerable<KeyValuePair<string, object>> CustomProperties { get; set; }
    }
}
```

This object holds all the information captured by KissLog, including:

- Request / Response properties
- All the log messages
- Application exceptions
- Logged files
- Custom properties

[ILogListener](ILogListener) receives this argument at `OnFlush()` method.

```csharp
public class ConsoleOutputListener : ILogListener
{
    public void OnFlush(FlushLogArgs args, ILogger logger)
    {
        HttpRequest request = args.WebProperties.Request;
        HttpResponse response = args.WebProperties.Response;
        IList<LogMessage> logMessages = args.MessagesGroups.SelectMany(p => p.Messages).OrderBy(p => p.DateTime).ToList();

        string url = request.Url.LocalPath;
        int httpStatusCode = (int)response.HttpStatusCode;

        // save the information
    }
}
```

---

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
- [WebProperties](WebProperties) - holds the HTTP Request and HTTP Response information captured by KissLog
