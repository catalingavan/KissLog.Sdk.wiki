```csharp
public class LogListenerParser
{
    public List<string> UrlsToIgnore = new List<string>();
    public List<string> ContentTypesToIgnore = new List<string>();

    public virtual bool ShouldLog(FlushLogArgs args, ILogListener logListener);
    public virtual bool ShouldLog(LogMessage logMessage, ILogListener logListener);
    public virtual void BeforeFlush(FlushLogArgs args, ILogListener logListener);
}
```

**NuGet Package** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [KissLog](https://www.nuget.org/packages/KissLog/) <br>
**Namespace** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; KissLog

LogListenerParser is the component used by [ILogListener](ILogListener) to determine if a request should be logged or not.

Developers can extend this class and apply custom rules for a log listener.

Contents

* [Example](LogListenerParser#Example)

## Example

```csharp
public class MyLogListenerParser : LogListenerParser
{
    public override bool ShouldLog(FlushLogArgs args, ILogListener logListener)
    {
        WebRequestProperties webProperties = args.WebRequestProperties;
        int responseStatusCode = (int)webProperties.Response.HttpStatusCode;
        string localPath = webProperties.Url.LocalPath;

        if(string.Compare(localPath, "/api/healthCheck", true) == 0 && responseStatusCode < 400)
        {
            // we don't log successful /api/healthCheck requests
            return false;
        }

        return base.ShouldLog(args, logListener);
    }
}
```

```csharp
KissLogConfiguration.Listeners.Add(
    new LocalTextFileListener(new MyTextFormatter(), Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        Parser = new MyLogListenerParser()
    }
);
```

---

### Related references

* [ILogListener](ILogListener) - component used to persist the logs