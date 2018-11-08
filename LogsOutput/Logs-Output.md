During an Http Request, ILogger stores the log messages in memory.

Only at the end of the request, the captured information will be persisted to the output locations.

This significantly improves the application throughput, avoiding frequent I/O, Network or Database operations.

Contents

* [ILogListener](Logs-Output#ILogListener)
* [Registering log listeners](Logs-Output#Registering-Log-Listeners)
* [Toggle log listeners](Logs-Output#Toggle-Log-Listeners)
   1. [Response Status Code](Logs-Output#Response-Status-Code)
   2. [Log levels](Logs-Output#Log-levels)
   3. [Custom rules](Logs-Output#Custom-rules)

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

> [FlushLogArgs](FlushLogArgs) argument contains all the information captured by KissLog for the current Http Request

KissLog comes with two built-in listeners:

* [LocalTextFileListener](LocalTextFileListener)
* [KissLogApiListener](KissLogApiListener)

## Registering log listeners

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

## Toggle log listeners

Log Listeners can be instructed to omit specific logs, based on several criterias:

1. [Response Status Code](Logs-Output#Response-Status-Code)
2. [Log levels](Logs-Output#Log-levels)
3. [Custom rules](Logs-Output#Custom-rules)

### Response Status Code

By setting MinimumResponseHttpStatusCode, a Log Listener will activate only if the specified condition is met.

In the example bellow, the listener will execute only if the Response was unsuccessful.

```csharp
KissLogConfiguration.Listeners.Add(
    new LocalTextFileListener(new MyTextFormatter(), Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // capture only Status Code >= 400
        MinimumResponseHttpStatusCode = 400
    }
);
```

### Log levels

By setting MinimumLogMessageLevel, a Log Listener will persist only the messages of which Log Level criteria is met.

In the example bellow, the listener will discard the log messages where Log Level < Warning, respectively Trace, Debug and Information.

**Note:** Even if all the log messages are discarded, the listener will still get activated.

```csharp
KissLogConfiguration.Listeners.Add(
    new LocalTextFileListener(new MyTextFormatter(), Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // keep Warning, Error and Critical messages
        MinimumLogMessageLevel = LogLevel.Warning
    }
);
```

### Custom rules

Developers can define custom rules for a log listener, by extending `LogListenerParser` class.

A common scenario is when an API is executed successively, therefore logging all the requests is unnecessary.

In the example bellow, the listener will ignore successful "/api/healthCheck" requests.

Creating **MyLogListenerParser.cs**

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

Providing the custom **MyLogListenerParser** to a log listener.

```csharp
KissLogConfiguration.Listeners.Add(
    new LocalTextFileListener(new MyTextFormatter(), Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        Parser = new MyLogListenerParser()
    }
);
```