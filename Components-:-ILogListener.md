[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **ILogListener**

## ILogListener

ILogListener is the component which allows you to create any persisting implementation for the log messages.

By implementing this interface, you can write any custom storage method.

```csharp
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

* **Local Text Files**, using [LocalTextFileListener](https://github.com/catalingavan/KissLog-net/wiki/Listeners-:-LocalTextFileListener)

* **[KissLog.net](https://kisslog.net)** cloud or on-premisses application, using [KissLogApiListener](https://github.com/catalingavan/KissLog-net/wiki/Listeners-:-KissLogApiListener)

You can [register the listeners](https://github.com/catalingavan/KissLog-net/wiki/Listeners#registering-listeners) by using `KissLogConfiguration.Listeners` container.

## Custom ILogListener

A basic example of an ILogListener which saves the logs data in Database, as JSON serialized strings.

```csharp
using MyApplication.EntityFramework;
using KissLog;
using Newtonsoft.Json;

namespace MyApplication.AspNetCore.Listeners
{
    public class DatabaseLogListener : ILogListener
    {
        public int MinimumResponseHttpStatusCode { get; set; } = 0;
        public LogLevel MinimumLogMessageLevel { get; set; } = LogLevel.Trace;
        public LogListenerParser Parser { get; set; } = new LogListenerParser();

        public void OnFlush(FlushLogArgs args)
        {
            // specific runtime condition to determine if we should log the request or not
            if (Parser.ShouldLog(args.WebRequestProperties, this) == false)
                return;

            string webRequestJson = JsonConvert.SerializeObject(args.WebRequestProperties);
            string logMessagesJson = JsonConvert.SerializeObject(args.MessagesGroups);

            var requestLog = new RequestLog
            {
                WebRequestJson = webRequestJson,
                LogMessagesJson = logMessagesJson
            };

            using (ServicesDbContext db = new ServicesDbContext())
            {
                db.RequestLogs.Add(requestLog);
                db.SaveChanges();
            }
        }
    }
}
```

Registering the Listener

```csharp
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        KissLogConfiguration.Listeners.Add(new DatabaseLogListener());
    }
}
```