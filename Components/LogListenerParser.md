```csharp
namespace KissLog
{
    public class LogListenerParser
    {
        public List<string> UrlsToIgnore;
        public List<string> ContentTypesToIgnore;

        public virtual bool ShouldLog(BeginRequestArgs args, ILogListener logListener);
        public virtual bool ShouldLog(LogMessage logMessage, ILogListener logListener);
        public virtual bool ShouldLog(FlushLogArgs args, ILogListener logListener);

        public virtual void BeforeFlush(FlushLogArgs args, ILogListener logListener);
    }
}
```

LogListenerParser is the component used by [ILogListener](ILogListener) to determine if a request should be logged or not.

`bool ShouldLog(BeginRequestArgs args, ILogListener logListener)` gets executed at the beginning of the request.

`bool ShouldLog(LogMessage logMessage, ILogListener logListener)` gets executed for each log message.

`bool ShouldLog(FlushLogArgs args, ILogListener logListener)` gets executed at the end of the request.

```
Begin GET /swagger/         <---- start of the request
                            <---- ShouldLog(BeginRequestArgs args)
                            <---- (if false, return;)


_logger.Debug("step 1");    <---- ShouldLog(LogMessage logMessage)
                            <---- (if false, skip;)

_logger.Debug("step 2");    <---- ShouldLog(LogMessage logMessage)
                            <---- (if false, skip;)

...
_logger.Debug("step n");    <---- ShouldLog(LogMessage logMessage)




END 200 OK GET /swagger/    <---- end of the request
                            <---- ShouldLog(FlushLogArgs args)
                            <---- (if false, do not save the logs)
```


## Example

Developers can extend this class and apply custom rules for a log listener.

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

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
