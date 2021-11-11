```csharp
namespace KissLog.Web
{
    public class HttpRequest
    {
        public Uri Url { get; set; }
        public string UserAgent { get; set; }
        public string HttpMethod { get; set; }
        public string RemoteAddress { get; set; }
        public string HttpReferer { get; set; }
        public bool IsNewSession { get; set; }
        public string SessionId { get; set; }
        public string MachineName { get; set; }
        public bool IsAuthenticated { get; set; }
        public UserDetails User { get; set; }
        public RequestProperties Properties { get; set; }
        public DateTime StartDateTime { get; set; }
    }
}
```

This object holds all the information captured by KissLog at the beggining of the HTTP request.

[ILogListener](ILogListener) receives this argument at `OnBeginRequest()` method.

```csharp
public class ConsoleOutputListener : ILogListener
{
    public void OnBeginRequest(HttpRequest httpRequest, ILogger logger)
    {
        string httpMethod = httpRequest.HttpMethod;
        string url = httpRequest.Url.LocalPath;

        Console.WriteLine($"{httpMethod} {url}");
    }
}
```

---

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
