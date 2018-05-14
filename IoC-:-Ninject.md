[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [IoC](https://github.com/catalingavan/KissLog-net/wiki/IoC) \ **Ninject**

## Injecting ILogger using Ninject

Update **NinjectWebCommon.cs**

```csharp
using KissLog;

namespace MyApplication.App_Start
{
    public static class NinjectWebCommon 
    {
        // code removed for simplicity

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