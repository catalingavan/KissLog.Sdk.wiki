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