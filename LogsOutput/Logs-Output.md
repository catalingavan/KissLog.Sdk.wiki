During an Http Request, ILogger stores the log messages in memory.

Only at the end of the request, the captured information will be persisted to the output locations.

This significantly improves the application throughput, avoiding frequent I/O, Network or Database operations.

Contents

* [ILogListener](Logs-Output#ILogListener)
* [Registering ILogListener](Logs-Output#Registering-Log-Listeners)
* [FlushLogArgs argument](Logs-Output#FlushLogArgs)

## ILogListener

| NuGet Package | Namespace |
| --- | --- |
| KissLog | KissLog |

```csharp
public interface ILogListener
{
    int MinimumResponseHttpStatusCode { get; set; }
    LogLevel MinimumLogMessageLevel { get; set; }
    LogListenerParser Parser { get; }

    void OnFlush(FlushLogArgs args);
}
```

ILogListener represents the component used by KissLog to persist the logs.

Implementing this contract, developers can create custom output locations for the log messages.

## Registering Log Listeners

Log Listeners are registered at Application startup code, using `KissLogConfiguration.Listeners` container.

> An application can have multiple log listeners registered

```csharp
private void RegisterKissLogListeners()
{
    KissLogConfiguration.Listeners.Add(new KissLogApiListener(
        "Organization_Id",
        "Application_Id",
        "Production"
    ));

    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(
        new TextFileFormatter(),
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs")
    ));
}
```

## FlushLogArgs

FlushLogArgs holds all the information captured by KissLog for an Http Request.

This argument is provided for `ILogListener.OnFlush()` method.

```csharp
public class FlushLogArgs
{
    // StartDateTime, EndDateTime, Uri, Claims, Headers, Request properties, Response properties
    public WebRequestProperties WebRequestProperties { get; }

    // Log messages
    public IEnumerable<LogMessagesGroup> MessagesGroups { get; }

    // Last error captured - if any
    public string ErrorMessage { get; }

    // Logged files
    public IEnumerable<LoggerFile> Files { get; }
}
```