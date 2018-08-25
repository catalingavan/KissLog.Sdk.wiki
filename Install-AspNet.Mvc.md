[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [Install Instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-Instructions) \ **AspNet Mvc**

[View sample application](https://github.com/catalingavan/KissLog-net-samples/tree/master/KissLog.Samples.AspNetMvc)

**Installation steps**

On the AspNetMvc project (host)

1. Install NuGet package **KissLog.AspNet.Mvc**

`PM> Install-Package KissLog.AspNet.Mvc`

2. Update **Global.asax**

```csharp
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        // Code removed for simplicity

        // Add KissLog exception filter
        GlobalFilters.Filters.Add(new KissLog.AspNet.Mvc.KissLogWebMvcExceptionFilterAttribute());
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

3. Accessing **ILogger** from Controller

```csharp
using KissLog;
using System.Web.Mvc;

namespace MyApplication.AspNetMvc.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;
        public HomeController()
        {
            _logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();
        }

        public ActionResult Index()
        {
            _logger.Info("Hello World! from AspNet Mvc application");
            return View();
        }
    }
}
```

That's all. For next step, [add a log listener](https://github.com/catalingavan/KissLog-net/wiki/Listeners).