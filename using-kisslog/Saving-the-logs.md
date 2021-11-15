KissLog saves the logs using log listeners.

Log listeners are services implementing ``ILogListener`` interface, and they are responsible for persisting the log events to an output location, such as a file or a database storage.

Log listeners are registered at application startup using the ``KissLogConfiguration.Listeners`` configuration object.

```csharp
static void Main(string[] args)
{
    KissLogConfiguration.Listeners
        .Add(new MongoDbLogListener("mongodb://localhost:27017"))
        .Add(new LocalTextFileListener("logs", FlushTrigger.OnFlush));

    var logger = new Logger();
    logger.Info("Hey!");

    Logger.NotifyListeners(logger);
}
```

## Using ``ILogListener``

``ILogListener`` interface exposes three methods which are invoked automatically on different stages of the Logger usage.

By implementing this interface, you can create any custom persistence logic.

```csharp
public interface ILogListener
{
    ILogListenerInterceptor Interceptor { get; }

    void OnBeginRequest(HttpRequest httpRequest);
    void OnMessage(LogMessage message);
    void OnFlush(FlushLogArgs args);
}
```

*OnBeginRequest()* is executed when a Logger with ``url`` parameter is initialized.

*OnMessage()* is executed when a log message is created.

*OnFlush()* is executed when ``Logger.NotifyListeners`` is invoked.

```csharp
static void Main(string[] args)
{
    var logger = new Logger(url: "Program/Main"); // <--- ILogListener.OnBeginRequest()

    logger.Debug("Hello to you");   // <--- ILogListener.OnMessage()

    Logger.NotifyListeners(logger); // <--- ILogListener.OnFlush()
}
```

## ``ILogListener.Interceptor``

The nullable ``Interceptor`` property can be used to control the output condition of the log listener.

If not null, the interceptor is invoked before executing the log listener events. If the result is ``false``, the corresponding method is not executed.

Using an interceptor:

```csharp
static void Main(string[] args)
{
    KissLogConfiguration.Listeners
        .Add(new LocalTextFileListener("logs", FlushTrigger.OnFlush)
        {
            Interceptor = new LogLevelInterceptor(LogLevel.Warning)
        });
}
```

**Example 1:**

A custom interceptor which filters the log messages by their verbosity level.

```csharp
public class LogLevelInterceptor : ILogListenerInterceptor
{
    private readonly LogLevel _minLogLevel;
    public LogLevelInterceptor(LogLevel minLogLevel)
    {
        _minLogLevel = minLogLevel;
    }

    public bool ShouldLog(LogMessage message, ILogListener listener)
    {
        if (message.LogLevel < _minLogLevel)
            return false;

        return true;
    }

    public bool ShouldLog(HttpRequest httpRequest, ILogListener listener)
    {
        return true;
    }

    public bool ShouldLog(FlushLogArgs args, ILogListener listener)
    {
        return true;
    }
}
```

**Example 2:**

A custom interceptor which ignores all the log events for the endpoints starting with _/api/secret/*_.

```csharp
public class SecretEndpointInterceptor : ILogListenerInterceptor
{
    public bool ShouldLog(HttpRequest httpRequest, ILogListener listener)
    {
        if (httpRequest.Url.LocalPath.StartsWith("/api/secret/"))
            return false;

        return true;
    }

    public bool ShouldLog(LogMessage message, ILogListener listener)
    {
        return true;
    }

    public bool ShouldLog(FlushLogArgs args, ILogListener listener)
    {
        return true;
    }
}
```

**Example 3:**

A custom interceptor which ignores all the 200 OK _/api/health-check_ requests.

```csharp
public class HealthCheckInterceptor : ILogListenerInterceptor
{
    public bool ShouldLog(FlushLogArgs args, ILogListener listener)
    {
        if(args.HttpProperties.Request.Url.LocalPath == "/api/health-check")
        {
            if (args.HttpProperties.Response.StatusCode == 200)
                return false;
        }

        return true;
    }

    public bool ShouldLog(HttpRequest httpRequest, ILogListener listener)
    {
        return true;
    }

    public bool ShouldLog(LogMessage message, ILogListener listener)
    {
        return true;
    }
}
```


