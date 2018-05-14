[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [IoC](https://github.com/catalingavan/KissLog-net/wiki/IoC) \ **Autofac**

## Injecting ILogger using Autofac

```csharp
using Autofac;
using Autofac.Integration.Mvc;

namespace MyApplication
{
    public class IoC
    {
        public static void Init()
        {
            var builder = new ContainerBuilder();

            builder.RegisterControllers(Assembly.GetExecutingAssembly());

            // Register ILogger
            builder
                .Register(p => KissLog.AspNet.Web.LoggerFactory.GetInstance())
                .As<ILogger>();

            var container = builder.Build();

            // Set MVC DI resolver to use our Autofac container
            DependencyResolver.SetResolver(new AutofacDependencyResolver(container));
        }
    }
}
```