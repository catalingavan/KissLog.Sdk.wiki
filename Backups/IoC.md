[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ **IoC**

### I have IoC framework

KissLog supports easily integration with most of the IoC frameworks available.

- [Ninject](https://github.com/catalingavan/KissLog-net/wiki/IoC-:-Ninject)

- [Autofac](https://github.com/catalingavan/KissLog-net/wiki/IoC-:-Autofac)

- [Unity](https://github.com/catalingavan/KissLog-net/wiki/IoC-:-Unity)

For `AspNetCore` applications, you don't have to do anything, because the `ILogger` is automatically registered.

After registering `ILogger` using IoC, you can simply retrieve it as a parameter.

```csharp
using KissLog;
using System.Web.Mvc;

namespace AspNetMvcDemoApp.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;
        public HomeController(ILogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            _logger.Info("Hello World! from AspNet Mvc application");

            return View();
        }
    }
}
```

### I don't have IoC framework

If you don't have an IoC framework installed, you can use the "Poor Man's Injection", by using the [Factory methods](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ILogger).

Please note that we get the `ILogger` instance from `Controller`, and pass it to the services as Constructor Injection.

```csharp
using KissLog;

public class MyService
{
    private readonly ILogger _logger;
    public MyService(ILogger logger)
    {
        _logger = logger;
    }
	
    public Bar()
    {
        
    }
}
```

```csharp
using KissLog;
using System.Web.Mvc;

namespace AspNetMvcDemoApp.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;
        private readonly MyService _myService;
        public HomeController()
        {
            _logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();
            _myService = new MyService(_logger);
        }

        public ActionResult Index()
        {
            _logger.Info("Hello World! from AspNet Mvc application");
            _myService.Bar();

            return View();
        }
    }
}
```