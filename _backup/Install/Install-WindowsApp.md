These steps describe how to install and configure KissLog for a Windows / Console application.

Steps

* [Install NuGet Packages](Install-WindowsApp#1-Install-NuGet-Packages)
* [Update Program.cs](Install-WindowsApp#2-Update-Programcs)
* [Use the ILogger](Install-WindowsApp#3-Use-the-ILogger)

### 1. Install NuGet Packages

Install NuGet package KissLog

```
PM> Install-Package KissLog
```

Install NuGet package KissLog.Apis.v1

```
PM> Install-Package KissLog.Apis.v1
```

### 2. Update Program.cs

Register the KissLog cloud listener at application startup.

Please make sure you update the `KissLogApiListener.UseAsync` property to **false**;

```csharp
using KissLog;
using KissLog.Apis.v1.Listeners;

namespace ConsoleApp_sample
{
    class Program
    {
        static void Main(string[] args)
        {
            ConfigureKissLog();
        }

        static void ConfigureKissLog()
        {
            // replace "Organization ID" and "Application ID" with corresponding values from KissLog account page
            string organizationId = "Organization_ID";
            string applicationId = "Application ID";

            ILogListener listener = new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(organizationId, applicationId))
            {
                UseAsync = false
            };

            KissLogConfiguration.Listeners.Add(listener);
        }
    }
}
```

### 3. Use the ILogger

For Windows / Console applications, the **ILogger** needs to be created and flushed manually.

This can be achieved by using a **try-catch-finally** block.

```csharp
using KissLog;
using KissLog.Apis.v1.Listeners;

namespace ConsoleApp_sample
{
    class Program
    {
        static void Main(string[] args)
        {
            ConfigureKissLog();

            Foo();
        }

        private static void Foo()
        {
            ILogger logger = new Logger(url: "Foo");  // Create the logger

            try
            {
                logger.Info("Foo started");

                // execute foo
            }
            catch(Exception ex)
            {
                logger.Error(ex);
                throw;
            }
            finally
            {
                logger.Info("Foo completed");

                Logger.NotifyListeners(logger);  // Notify the listeners
            }
        }

        private static void Bar()
        {
            ILogger logger = new Logger(url: "Bar");  // Create the logger

            try
            {
                logger.Info("Bar started");

                // execute bar
            }
            catch(Exception ex)
            {
                logger.Error(ex);
                throw;
            }
            finally
            {
                logger.Info("Bar completed");

                Logger.NotifyListeners(logger);  // Notify the listeners
            }
        }
    }
}
```