In some scenarios you need to log messages during the application startup, prior to any logging configuration.

This can be achieved by invoking a listener programmatically.

In the example below you will save the Application Startup events to a local text file using ``LocalTextFileListener``.

```csharp
using KissLog;
using KissLog.Listeners.FileListener;
using System;

namespace AspNetCore_WebApp
{
    public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;

            Logger logger = new Logger(url: "Startup");
            try
            {
                logger.Debug("Executing an important startup code");

                string message = null;
                int length = message.Length;    // will throw NullReferenceException
            }
            catch (Exception ex)
            {
                logger.Error(ex);
                throw;
            }
            finally
            {
                FlushLogArgs flushLogArgs = FlushLogArgsFactory.Create(new[] { logger });
                
                // programmatically invoke LocalTextFileListener
                var listener = new LocalTextFileListener("logs", FlushTrigger.OnFlush);
                listener.OnFlush(flushLogArgs);
            }
        }

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services)
        {
            // [ ... ]
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            // [ ... ]
        }
    }
}
```

![Application Startup logs](images/Application-Startup-logs.png)
