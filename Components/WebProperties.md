```csharp
namespace KissLog.Web
{
    public class WebProperties
    {
        public HttpRequest Request { get; set; }
        public HttpResponse Response { get; set; }
    }
}
```

This object holds the HTTP Request and HTTP Response information captured by KissLog.

[ILogListener](ILogListener) receives this argument at `OnFlush()` method.

```csharp
public class ConsoleOutputListener : ILogListener
{
    public void OnFlush(FlushLogArgs args, ILogger logger)
    {
        HttpRequest request = args.WebProperties.Request;
        HttpResponse response = args.WebProperties.Response;

        string url = request.Url.LocalPath;
        int httpStatusCode = (int)response.HttpStatusCode;

        Console.WriteLine($"{url} {httpStatusCode}");
    }
}
```

---

Related references

- [HttpRequest](HttpRequest) - holds the HTTP Request information captured by KissLog
- [HttpResponse](HttpResponse) - holds the HTTP Response information captured by KissLog
- [ILogListener](ILogListener) - component used by KissLog to save the logs
