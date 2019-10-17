```csharp
namespace KissLog
{
    public interface ILogListener
    {
        int MinimumResponseHttpStatusCode { get; }
        LogLevel MinimumLogMessageLevel { get; }
        LogListenerParser Parser { get; }

        void OnBeginRequest(HttpRequest httpRequest, ILogger logger);
        void OnMessage(LogMessage message, ILogger logger);
        void OnFlush(FlushLogArgs args, ILogger logger);
    }
}
```

ILogListener represents the component used by KissLog to save the logs.

ILogListener methods are triggered automatically on three separate events:

* OnBeginRequest([HttpRequest](HttpRequest) httpRequest)

* OnMessage(LogMessage message)

* OnFlush([FlushLogArgs](FlushLogArgs) args)

Events example for a web application (.NET Core, AspNet MVC, AspNet WebApi):

```
Begin GET /swagger/
                            <---- OnBeginRequest(HttpRequest httpRequest)



_logger.Debug("step 1");    <---- OnMessage(LogMessage message)

_logger.Debug("step 2");    <---- OnMessage(LogMessage message)

...
_logger.Debug("step n");    <---- OnMessage(LogMessage message)



END 200 OK GET /swagger/
                            <---- OnFlush(FlushLogArgs args)
```

Events example for a Console applicatation:

```csharp
private static void Foo()
{
    ILogger logger = new Logger(url: "Foo");
                                        <---- OnBeginRequest(HttpRequest httpRequest)


    try
    {
        logger.Info("Foo started");     <---- OnMessage(LogMessage message)
    }
    catch(Exception ex)
    {
        logger.Error(ex);               <---- OnMessage(LogMessage message)
        throw;
    }
    finally
    {
        Logger.NotifyListeners(logger);
    }                                   <---- OnFlush(FlushLogArgs args)
}
```

## Properties

### int MinimumResponseHttpStatusCode

By setting this property, the log listener will activate only if the specified condition is met.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // capture only Response.StatusCode >= 400
        MinimumResponseHttpStatusCode = 400
    });
}
```

### LogLevel MinimumLogMessageLevel

By setting this property, the log listener will save only the messages of which log level criteria is met.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        // capture only Warning, Error and Critical messages
        MinimumLogMessageLevel = LogLevel.Warning
    });
}
```

### [LogListenerParser](LogListenerParser) Parser

This property allows for more configuration when subscribing to log events.

For example, you can extend the default [LogListenerParser](LogListenerParser) to ignore the **OK "/api/healthCheck"** requests.

```csharp
public class MyLogListenerParser : LogListenerParser
{
    public override bool ShouldLog(FlushLogArgs args, ILogListener logListener)
    {
        HttpRequest request = args.WebProperties.Request;
        HttpResponse response = args.WebProperties.Response;

        string url = request.Url.LocalPath;
        int httpStatusCode = (int)response.HttpStatusCode;

        if(string.Compare(url, "/api/healthCheck", true) == 0 && httpStatusCode == 200)
        {
            return false;
        }

        return base.ShouldLog(args, logListener);
    }
}
```

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        Parser = new MyLogListenerParser()
    });
}
```

---

Related references

- [Logs output](Logs-Output)
- [Usage](Usage)
- [Configuration](Configuration) - KissLog configuration
- [LogListenerParser](LogListenerParser) - component used to determine if a request should be logged or not
