If you have a web application which regulary executes a repetitive request, such as ``/api/healthcheck``, logging this event every time can be redundant, or it can pollute the logs output location (such as a text file).

In this example we will create a custom ``MyCustomInterceptor`` which will ignore all the 200 OK ``/api/healthcheck`` requests.

Because our logic depends on the Response.StatusCode, we will hook to the ``bool ShouldLog(FlushLogArgs args)`` event, which is executed at the end of the http request.

```csharp
using KissLog;
using KissLog.Http;

namespace MyApplication
{
    public class MyCustomInterceptor : ILogListenerInterceptor
    {
        public bool ShouldLog(FlushLogArgs args, ILogListener listener)
        {
            if(args.HttpProperties.Request.Url.LocalPath == "/api/healthcheck")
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
}
```

Specify the custom interceptor when registering the log listener:

```csharp
private static void ConfigureKissLog()
{
    KissLogConfiguration.Listeners
        .Add(new RequestLogsApiListener(new Application("KissLog.OrganizationId", "KissLog.ApplicationId"))
        {
            ApiUrl = "https://api.kisslog.net",
            Interceptor = new MyCustomInterceptor()
        });
}
```
