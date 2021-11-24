Welcome to KissLog wiki.

This section contains documentation and examples of using KissLog framework.

If you are in trouble, or if you have questions or suggestions, please [open an issue](https://github.com/KissLog-net/KissLog.Sdk/issues).

```csharp
using KissLog;

namespace ConsoleApp
{
    class class Program
    {
        static void Main(string[] args)
        {
            KissLogConfiguration.Listeners
                .Add(new SendFeedbackListener());

            var logger = new Logger();

            try
            {
                logger.Info("Start here --->");
            }
            finally
            {
                Logger.NotifyListeners(logger);
            }
        }
    }
}
```
