## ILogListener

ILogListener is the component which allows you to create any persisting implementation for the log messages.

By implementing this interface, you can write any custom storage method.

```
namespace KissLog
{
    public interface ILogListener
    {
        int MinimumResponseHttpStatusCode { get; }

        LogLevel MinimumLogMessageLevel { get; }

        LogListenerParser Parser { get; }

        void OnFlush(FlushLogArgs args);
    }
}
```

KissLog comes with build-in listeners, which allows you to persist the log messages to:

* **Text Files**
```
new LocalTextFileListener()
```
* **[KissLog.net](https://kisslog.net)** cloud or on-premisses
```
new KissLogApiListener()
```

You can [register the listeners](https://github.com/catalingavan/KissLog-net/wiki/Listeners#registering-listeners) by using `KissLogConfiguration.Listeners` container.