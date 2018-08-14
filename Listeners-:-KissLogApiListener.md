[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **KissLogApiListener**

## KissLogApiListener

`KissLogApiListener` is the built-in listener for KissLog, which saves the log messages to [KissLog.net](https://kisslog.net) cloud or on-premises application.

![Cloud output](https://preview.ibb.co/b7Styy/frame_2.png)

To use this listener, you need to provide the `OrganizationId`, `ApplicationId` and `Environment` identifiers for the application.

The log messages are sent asynchronously using REST apis.

Like any other Listener, you have the flexibility to [filter what data](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data) gets persisted.

```csharp
using KissLog.Apis.v1.Listeners;

public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        KissLogConfiguration.Listeners.Add(new KissLogApiListener(
            ConfigurationManager.AppSettings["KissLog.OrganizationId"],
            ConfigurationManager.AppSettings["KissLog.ApplicationId"],
            ConfigurationManager.AppSettings["KissLog.Environment"]        
        ));
    }
}
```

You find the `ApplicationId` identifier from [KissLog.net](https://kisslog.net) application details page.

![ApplicationId](https://preview.ibb.co/iLoiWJ/2.png)

`KissLog.Environment` is optional (can be `null`), and, if specified, it should match one of the Environments defined for the organization.