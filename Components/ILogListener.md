```csharp
public interface ILogListener
{
    int MinimumResponseHttpStatusCode { get; set; }
    LogLevel MinimumLogMessageLevel { get; set; }
    LogListenerParser Parser { get; }

    void OnFlush(FlushLogArgs args);
}
```

**NuGet Package** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [KissLog](https://www.nuget.org/packages/KissLog/) <br>
**Namespace** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; KissLog

ILogListener represents the component used by KissLog to persist the logs.

Implementing this contract, developers can create custom output locations for the log messages.

Log listeners are registered at Application startup code, using `KissLogConfiguration.Listeners` container.

Global.asax example:

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new KissLogApiListener(/**/));
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(/**/));
}
```

---

### Related references

* [LogListenerParser](LogListenerParser) - determine if a request should be logged or not
* [FlushLogArgs](FlushLogArgs) - holds all the information captured by KissLog for an Http Request
* [KissLogApiListener](KissLogApiListener) - KissLog cloud output
* [LocalTextFileListener](LocalTextFileListener) - Local text files output