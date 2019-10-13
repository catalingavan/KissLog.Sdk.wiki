For Windows / Console applications, we need to create and flush the [ILogger](ILogger) manually.

This can be achieved by using a **try-catch-finally** block.

```csharp
class Program
{
    static void Main(string[] args)
    {
        // create the logger
        ILogger logger = new Logger(url: "Main");

        try
        {
            // execute main
        }
        catch(Exception ex)
        {
            logger.Error(ex);
            throw;
        }
        finally
        {
            // flush the logger
            Logger.NotifyListeners(logger);
        }
    }
}
```

Flushing the logger in the **finally** block ensures that the `ILogListener.OnFlush(FlushLogArgs args)` method will get invoked.

## Acquire logger instance

```csharp
ILogger logger = new Logger(url: "MethodName");
```

The `url` parameter is used as an identifier of the current method which is being executed.

Each different method should create and flush a different instance of [ILogger](ILogger).

```csharp
class Program
{
    static void Foo()
    {
        ILogger logger = new Logger(url: "Foo");

        try
        {
            // execute foo
        }
        finally
        {
            Logger.NotifyListeners(logger);
        }
    }

    static void Bar()
    {
        ILogger logger = new Logger(url: "Bar");

        try
        {
            // execute bar
        }
        finally
        {
            Logger.NotifyListeners(logger);
        }
    }
}
```

## Full example

```csharp
namespace ConsoleApp_sample
{
    class Program
    {
        static void Main(string[] args)
        {
            ConfigureKissLog();

            ILogger logger = new Logger(url: "Main");

            try
            {
                logger.Debug("Hello world from Console application!");
            }
            catch (Exception ex)
            {
                logger.Error(ex);
                throw;
            }
            finally
            {
                Logger.NotifyListeners(logger);
            }
        }

        static void ConfigureKissLog()
        {
            string organizationId = "0337cd29-a56e-42c1-a48a-e900f3116aa8";
            string applicationId = "c49f1fa1-00b8-4a43-8bc6-b327c08fb229";

            KissLogConfiguration.Listeners.Add(
                new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(organizationId,applicationId))
                {
                    UseAsync = false
                });
        }
    }
}
```

![Console app logs](https://kisslog.net/cdn/wiki/ConsoleApp/example.png "Console app logs")