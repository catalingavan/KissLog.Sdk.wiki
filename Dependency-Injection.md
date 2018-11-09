Integrating KissLog with Dependency Injection frameworks is a simple process.

When we register the ILogger, we simply instruct the IoC Container to execute the `LoggerFactory.GetInstance()` method anytime it is requested.

Calling `LoggerFactory.GetInstance()` multiple times will return the same ILogger instance per Http Request.

**Examples**

* [.NET Core](Dependency-Injection#net-core)
* [Unity](Dependency-Injection#Unity)
* [Ninject](Dependency-Injection#Ninject)
* [Autofac](Dependency-Injection#Autofac)

## .NET Core

For .NET Core appplications, ILogger is already registered on the DI Container as part of Install process.

Implementation can be found on **Startup.cs**

```csharp
using KissLog;

namespace KissLog.Samples.AspNetCore
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddScoped<ILogger>((context) =>
            {
                IHttpContextAccessor httpContextAccessor = context.GetService<IHttpContextAccessor>();
                return KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor);
            });
        }
    }
}
```

## Unity

Update **UnityContainer**

```csharp
using KissLog;

namespace MyApplication
{
    public static class UnityConfig 
    {
        private static void ConfigureContainer()
        {
            var container = new UnityContainer();

            container.RegisterType<ILogger>(
                new InjectionFactory(u => KissLog.AspNet.Web.LoggerFactory.GetInstance())
            );
        }
    }
}
```

## Ninject

Update **NinjectWebCommon.cs**

```csharp
using KissLog;

namespace MyApplication.App_Start
{
    public static class NinjectWebCommon 
    {
        private static void RegisterServices(IKernel kernel)
        {
            kernel.Bind<ILogger>().ToMethod((context) =>
            {
                return KissLog.AspNet.Web.LoggerFactory.GetInstance();
            });
        }
    }
}
```

## Autofac

Update **ContainerBuilder**

```csharp
using KissLog;

namespace MyApplication
{
    public static class AutofacConfig
    {
        private static void ConfigureContainer()
        {
            var builder = new ContainerBuilder();

            builder
                .Register(p => KissLog.AspNet.Web.LoggerFactory.GetInstance())
                .As<ILogger>();
        }
    }
}
```