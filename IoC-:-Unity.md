[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [IoC](https://github.com/catalingavan/KissLog-net/wiki/IoC) \ **Unity**

## Registering ILogger using Unity

Unity Configuration

```csharp
namespace MyApplication
{
    public class IoC
    {
        public static IUnityContainer Init()
        {
            var container = new UnityContainer();

            // code removed for simplicity

            // Register KissLog ILogger
            container.RegisterType<ILogger>(new InjectionFactory(u => KissLog.AspNet.Web.LoggerFactory.GetInstance()));

            return container;
        }
    }
}
```

**Global.asax**

```csharp
public class MvcApplication : HttpApplication
{
    protected void Application_Start()
    {
        // Code removed for simplicity
        // IoC bootstrap
         var unityContainer = IoC.Init();

        var unityDependencyResolver = new UnityDependencyResolver(unityContainer);
        DependencyResolver.SetResolver(unityDependencyResolver);
    }
}
```