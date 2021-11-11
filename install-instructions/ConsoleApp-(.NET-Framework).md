These steps describe how to install and configure KissLog for a .NET Framework Console application ([sample app](https://github.com/KissLog-net/KissLog.Sdk/tree/master/testApps/ConsoleApp_NetFramework)).

By following the install instructions, you will:

- create a logger instance and use it throughout the ``Main(string[] args)`` method execution
- register ``LocalTextFileListener`` listener which will save the captured data to ``logs`` folder

## Instructions

1. Install NuGet Package

```text
PM> Install-Package KissLog
```

2. Update **Program.cs**

```csharp
using KissLog;
using KissLog.Listeners.FileListener;

namespace ConsoleApp_NetFramework
{
    class Program
    {
        static void Main(string[] args)
        {
            // create a "global" logger and update Logger.Factory.Get() to return this instance
            Logger.SetFactory(new KissLog.LoggerFactory(new Logger(url: "ConsoleApp/Main")));

            ConfigureKissLog();

            IKLogger logger = Logger.Factory.Get();
            
            logger.Trace("Trace log");

            try
            {
                StringBuilder sb = null;
                sb.AppendLine("Will throw NullRef exception");
            }
            catch(Exception ex)
            {
                logger.Error(ex);
            }
            finally
            {
                // notify the listeners
                var loggers = Logger.Factory.GetAll();
                Logger.NotifyListeners(loggers);
            }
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

Logs can be written using ``KissLog.IKLogger`` interface.

Use ``Logger.Factory.Get()`` to receive the logger instance, which, in this case, is programmed to return the "global" logger created at the begining of the method (line 8).

Call ``Logger.NotifyListeners()`` ath the end of the method execution, which will flush the logs to all the registered listeners.

```csharp
namespace ConsoleApp_NetCore
{
    class Program
    {
        static void Main(string[] args)
        {
            // "global" logger
            Logger.SetFactory(new KissLog.LoggerFactory(new Logger(url: "ConsoleApp/Main")));

            // [...]

            // returns the "global" logger
            IKLogger logger = Logger.Factory.Get();
            
            logger.LogTrace("Trace log");
            logger.LogDebug("Debug log");
            logger.LogInformation("Information log");
            
            var loggers = Logger.Factory.GetAll();
            Logger.NotifyListeners(loggers);
        }
    }
}
```
