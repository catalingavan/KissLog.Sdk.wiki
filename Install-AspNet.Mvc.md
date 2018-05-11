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