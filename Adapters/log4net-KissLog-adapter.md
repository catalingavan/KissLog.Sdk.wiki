Apache [log4Net](https://logging.apache.org/log4net/) library represents a tool which helps the programmers to output log statements to a variety of output targets.

KissLog provides `log4net` integration, which allows developers to save `log4net` messages to KissLog.net cloud.

Before starting, please make sure that KissLog has been installed by following the **Install Instructions**.

Steps

* [Install NuGet Package](#1-Install-NuGet-Package)
* [Update log4net config](#2-Update-log4net-config)
* [Testing integration](#3-Testing-integration)

### 1. Install NuGet Package

Install NuGet package KissLog.Adapters.log4net

```
PM> Install-Package KissLog.Adapters.log4net
```

### 2. Update log4net config

Note: Depending on the project, log4net configuration can be found either on a stand-alone file, like `log4net.config`, or can be found inside `web.config`.

```xml
<log4net>
  <root>
    <level value="ALL" />
    <appender-ref ref="KissLog" />
  </root>
  <appender name="KissLog" type="KissLog.Adapters.log4net.KissLogAppender, KissLog.Adapters.log4net">
    <layout type="log4net.Layout.SimpleLayout"></layout>
  </appender>
</log4net>
```

### 3. Testing integration

At this point, all the log messages captured by `log4net.ILog` logger will be also sent to all KissLog [logs output](Logs-Output).

```csharp
namespace Samples.Log4NetAdapter.Controllers
{
    public class HomeController : Controller
    {
        private readonly log4net.ILog _logger;
        public HomeController()
        {
            _logger = log4net.LogManager.GetLogger(System.Reflection.MethodBase.GetCurrentMethod().DeclaringType);
        }

        public ActionResult About()
        {
            ViewBag.Message = "Your application description page.";

            _logger.Debug("Hello world from Log4Net!");

            System.Threading.Thread.Sleep(300);

            _logger.Info(new { Id = 10, Price = 100.4M, Name = "Product 1" });

            return View();
        }
    }
}
```

![log4net on KissLog cloud](https://kisslog.net/Content/images/documentation/adapters/log4net.png "log4net on KissLog cloud")