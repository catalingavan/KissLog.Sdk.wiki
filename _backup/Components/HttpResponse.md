```csharp
namespace KissLog.Web
{
    public class HttpResponse
    {
        public HttpStatusCode HttpStatusCode { get; set; }
        public DateTime EndDateTime { get; set; }
        public ResponseProperties Properties { get; set; }
    }
}
```

This object holds all the information captured by KissLog at the end of the HTTP request.

[ILogListener](ILogListener) receives this argument at `OnFlush()` method.

```csharp
public class ConsoleOutputListener : ILogListener
{
    public void OnFlush(FlushLogArgs args, ILogger logger)
    {
        HttpResponse response = args.WebProperties.Response;

        int httpStatusCode = (int)response.HttpStatusCode;
        DateTime dateTime = response.EndDateTime;

        Console.WriteLine($"{httpStatusCode} {dateTime.ToString("o")}");
    }
}
```

---

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
