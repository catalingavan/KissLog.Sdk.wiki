These steps describe how to install and configure KissLog for a .NET Core Console application ([sample app](https://github.com/KissLog-net/KissLog.Sdk/tree/master/testApps/ConsoleApp_NetCore)).

By following the install instructions, you will:

- create a "main" logger instance and use it throughout the ``Main(string[] args)`` method execution
- register KissLog as ``Microsoft.Extensions.Logging.ILogger<>`` adapter
- register ``LocalTextFileListener`` listener which will save the captured data to ``logs`` folder
- flush the logs and notify the registered listeners

## Instructions

1. Install NuGet Package

```text
PM> Install-Package KissLog.AspNetCore
```

2. Update **Program.cs**

```csharp
using KissLog;
using KissLog.AspNetCore;
using KissLog.Formatters;
using KissLog.Listeners.FileListener;

namespace ConsoleApp_NetCore
{
    class Program
    {
        static void Main(string[] args)
        {
            // create a "main" logger and update Logger.Factory.Get() to always return this instance
            Logger.SetFactory(new KissLog.LoggerFactory(new Logger(url: "ConsoleApp/Main")));

            ConfigureKissLog();

            IConfiguration configuration = new ConfigurationBuilder()
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .Build();

            var serviceCollection = new ServiceCollection();
            ConfigureServices(serviceCollection, configuration);
            var serviceProvider = serviceCollection.BuildServiceProvider();

            ILogger logger = serviceProvider.GetService<ILogger<Program>>();
            
            logger.LogTrace("Trace log");

            try
            {
                StringBuilder sb = null;
                sb.AppendLine("Will throw NullRef exception");
            }
            catch(Exception ex)
            {
                logger.LogError(ex, "Unexpected exception");
            }
            finally
            {
                // notify the listeners
                var loggers = Logger.Factory.GetAll();
                Logger.NotifyListeners(loggers);
            }
        }

        private static void ConfigureServices(IServiceCollection services, IConfiguration configuration)
        {
            services.AddLogging(logging =>
            {
                logging
                    .AddConfiguration(configuration.GetSection("Logging"))
                    .AddKissLog(options =>
                    {
                        options.Formatter = (FormatterArgs args) =>
                        {
                            if (args.Exception == null)
                                return args.DefaultValue;

                            string exceptionStr = new ExceptionFormatter().Format(args.Exception, args.Logger);

                            return string.Join(Environment.NewLine, new[] { args.DefaultValue, exceptionStr });
                        };
                    });
            });
        }

        private static void ConfigureKissLog()
        {
            KissLogConfiguration.Listeners
                .Add(new LocalTextFileListener("logs", FlushTrigger.OnFlush));
        }
    }
}
```

## Write logs

Logs can be written using ``Microsoft.Extensions.Logging.ILogger<>`` interface.

Call ``Logger.NotifyListeners()`` at the end of the method execution to flush the logs and notify the registered listeners (line 19).

```csharp
namespace ConsoleApp_NetCore
{
    class Program
    {
        static void Main(string[] args)
        {
            // "main" logger
            Logger.SetFactory(new KissLog.LoggerFactory(new Logger(url: "ConsoleApp/Main")));

            // [...]

            ILogger logger = serviceProvider.GetService<ILogger<Program>>();
            
            logger.LogTrace("Trace log");
            logger.LogDebug("Debug log");
            logger.LogInformation("Information log");
            
            var loggers = Logger.Factory.GetAll();
            Logger.NotifyListeners(loggers);
        }
    }
}
```
