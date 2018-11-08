[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [Install Instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-Instructions) \ **AspNet WebApi**

On the AspNet WebApi project (host)

1. Install NuGet package **KissLog.AspNet.WebApi**

`PM> Install-Package KissLog.AspNet.WebApi`

2. Update **Global.asax**

```csharp
public class WebApiApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        // code removed for simplicity
    }

    protected void Application_Error(object sender, EventArgs e)
    {
        Exception exception = Server.GetLastError();
        if (exception != null)
        {
            var logger = LoggerFactory.GetInstance();

            // log exceptions which are triggered by initial startup code
            if (!logger.WillHandleTheRequest())
            {
                logger.Error(exception);
                Logger.NotifyListeners(logger);
            }
        }
    }

    // Register HttpModule
    public static KissLog.AspNet.Web.KissLogHttpModule KissLogHttpModule = new KissLog.AspNet.Web.KissLogHttpModule();

    public override void Init()
    {
        base.Init();

        KissLogHttpModule.Init(this);
    }
}
```

3. Update **WebApiConfig.cs**

```csharp
using KissLog.AspNet.WebApi;
using System.Web.Http.ExceptionHandling;

public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        // Code removed for simplicity

        // Add KissLog Exception logger
        config.Services.Replace(typeof(IExceptionLogger), new KissLogExceptionLogger());
        
        // Add KissLog exception filter
        config.Filters.Add(new KissLogWebApiExceptionFilterAttribute());

        // Code removed for simplicity
    }
}
```

4. Accessing **ILogger** from Controller

```csharp
using KissLog;

namespace MyApplication.AspNetWebApi.Controllers
{
    public class ValuesController : ApiController
    {
        private readonly ILogger _logger;
        public ValuesController()
        {
            _logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();
        }

        public IEnumerable<string> Get()
        {
            _logger.Info("Hello World! from AspNet WebApi application");
            return new string[] { "value1", "value2" };
        }
    }
}
```

That's all. For next step, [add a log listener](https://github.com/catalingavan/KissLog-net/wiki/Listeners).