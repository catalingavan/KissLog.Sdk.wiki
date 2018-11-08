[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ **Legacy Applications**

You can integrate KissLog in existing Applications, which contains legacy code - without breaking existing functionality.

Lets assume the following scenario:

In the current application, there already exists an `IMyLogger` interface used to log messages.

```csharp
namespace MyApplication.Core.Logging
{
    public interface IMyLogger
    {
        void Debug(string message);
        void Info(string message);
        void Error(string message);
    }
}
```

You can integrate KissLog, and make use of the specific KissLog features, by following these steps:

All the changes happens only on the root project (AspNetCore, AspNet Mvc, AspNet WebApi)

1. [Install](https://github.com/catalingavan/KissLog-net/wiki/Install-AspNetCore) the appropriate NuGet package.

2. Create an [Adapter](https://stackoverflow.com/questions/1299167/understanding-adapter-pattern) class.

The Adapter acts as `IMyLogger` interface, because it implements it.

But, the actual implementation is _redirected_ to `KissLog.ILogger` instance.

```csharp
using MyApplication.Core.Logging;
using KissLog;

namespace MyApplication.AspNetMvc
{
    public class KissLogAdapter : IMyLogger
    {
        private ILogger GetLogger()
        {
            return KissLog.AspNet.Web.LoggerFactory.GetInstance();
        }
	
        public void Debug(string message)
        {
            ILogger logger = GetLogger();
            logger.Debug(message);
        }
		
        public void Info(string message)
        {
            ILogger logger = GetLogger();
            logger.Info(message);
        }
		
        public void Error(string message)
        {
            ILogger logger = GetLogger();
            logger.Error(message);
        }
    }
}
```

3. Replace the original `MyLogger` implementation with the new `KissLogAdapter` implementation.

If you are using IoC framework, this should happen at composition root.

Everything else will stay the same, because in the application, you are still using `IMyLogger` interface. Nothing has changed.

```csharp
namespace MyApplication.Services
{
    public class MyService
    {
        // notice that the service is not changed. It still uses an instance of `IMyLogger`
        private readonly IMyLogger _logger;
        public MyService(IMyLogger logger)
        {
            _logger = logger;
        }
		
        public Bar()
        {
			
        }
    }
}
```

```csharp
using MyApplication.Core.Logging;
using MyApplication.Services;
using System.Web.Mvc;

namespace MyApplication.AspNetMvc.Controllers
{
    public class HomeController : Controller
    {
        private readonly IMyLogger _logger;
        private readonly MyService _myService;
        public HomeController()
        {
            _logger = new KissLogAdapter();
            _myService = new MyService(_logger);
        }

        public ActionResult Index()
        {
            _logger.Info("Hello World! using Adapter");
            _myService.Bar();

            return View();
        }
    }
}
```

You can use all the KissLog features like normal.

- [Exceptions Handling](https://github.com/catalingavan/KissLog-net/wiki/Exceptions-Handling)
- [Requests Tracking](https://github.com/catalingavan/KissLog-net/wiki/Requests-Tracking)
- [Listeners](https://github.com/catalingavan/KissLog-net/wiki/Listeners)
- [Filtering Data](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data)