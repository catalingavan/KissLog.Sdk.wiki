> **Contents**
> 
> - [Scoped lifetime](#Scoped-lifetime)
> - [Console applications](#Console-applications)
> - [Web applications](#Web-applications)
> - [.NET Core](#Net-Core)
> - [Using an IoC container](#Using-an-IoC-container)

## Scoped lifetime

``Logger`` has a scoped lifetime.

All the created events (messages) are saved in-memory and are flushed when ``Logger.NotifyListeners(logger)`` is executed.

For this reason, it is important to use the same logger instance throughout the entire code execution.

## Console applications

For console applications, you inject the logger using ``Logger.SetFactory()`` and you resolve it using ``Logger.Factory.Get()``.

```csharp
using KissLog;

namespace ConsoleApp_NetFramework
{
    class Program
    {
        static void Main(string[] args)
        {
            // inject the logger
            Logger.SetFactory(new LoggerFactory(new Logger()));

            // resolve the logger
            var logger = Logger.Factory.Get();
            logger.Trace("Hey, I am the same logger created on line 10");

            Foo();

            Logger.NotifyListeners(logger);
        }

        static void Foo()
        {
            var logger = Logger.Factory.Get();
            logger.Debug("I am also the same logger created on line 10");
        }
    }
}
```

## Web applications

For web applications, the logger is managed automatically by KissLog and can be resolved using ``Logger.Factory.Get()``.

```csharp
using KissLog;
using System.Web.Mvc;

namespace AspNet.Mvc.Controllers
{
    public class HomeController : Controller
    {
        private readonly IKLogger _logger;
        public HomeController()
        {
            // resolve the logger
            _logger = Logger.Factory.Get();
        }

        public ActionResult Index()
        {
            _logger.Debug("Hey, I am a web application");

            return View();
        }
    }
}
```

## .NET Core

For .NET Core ([web apps](/.NET-Core-Web-App) and [console apps](/ConsoleApp-(.NET-Core))), KissLog is configured to be used as ``Microsoft.Extensions.Logging.ILogger<>`` adapter.

For this reason, there is no need to inject the logger, as this is automatically handled by .NET Core.

Logs are written using ``Microsoft.Extensions.Logging.ILogger<>`` interface.

## Using an IoC container

For console applications, do not use IoC containers to inject the ``Logger``, as this might not work as expected.

For web applications, IoC containers can be used to resolve at runtime the call to ``Logger.Factory.Get()``.

- [Ninject](#Injecting-Logger-using-Ninject)
- [Unity](#Injecting-Logger-using-Unity)
- [Autofac](#Injecting-Logger-using-Autofac)

### Injecting ``Logger`` using ``Ninject``

```csharp
namespace MyApplication
{
    public static class NinjectWebCommon
    {
        private static void RegisterServices(IKernel kernel)
        {
            kernel.Bind<IKLogger>().ToMethod((context) =>
            {
                return Logger.Factory.Get();
            });
        }
    }
}
```

```csharp
using KissLog;
using System.Web.Mvc;

namespace MyApplication.Controllers
{
    public class HomeController : Controller
    {
        private readonly IKLogger _logger;
        public HomeController(IKLogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            _logger.Debug("Hey, I have been injected using Ninject");

            return View();
        }
    }
}
```

### Injecting ``Logger`` using ``Unity``

```csharp
namespace MyApplication
{
    public static class UnityConfig
    {
        private static void ConfigureContainer()
        {
            var container = new UnityContainer();

            container.RegisterType<IKLogger>(
                new InjectionFactory(u => Logger.Factory.Get())
            );
        }
    }
}
```

```csharp
using KissLog;
using System.Web.Mvc;

namespace MyApplication.Controllers
{
    public class HomeController : Controller
    {
        private readonly IKLogger _logger;
        public HomeController(IKLogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            _logger.Debug("Hey, I have been injected using Unity");

            return View();
        }
    }
}
```

### Injecting ``Logger`` using ``Autofac``

```csharp
namespace MyApplication
{
    public static class AutofacConfig
    {
        private static void ConfigureContainer()
        {
            var builder = new ContainerBuilder();

            builder
                .Register(p => Logger.Factory.Get())
                .As<IKLogger>();
        }
    }
}
```

```csharp
using KissLog;
using System.Web.Mvc;

namespace MyApplication.Controllers
{
    public class HomeController : Controller
    {
        private readonly IKLogger _logger;
        public HomeController(IKLogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            _logger.Debug("Hey, I have been injected using Autofac");

            return View();
        }
    }
}
```
