
A logger is a simple container which stores the created logs in-memory.

To create and use a logger, simply initialize a new ``Logger`` instance.

```csharp
using KissLog;

namespace KissLogExample
{
    class Program
    {
        static void Main(string[] args)
        {
            var logger = new Logger();
            logger.Trace("Trace log");
            logger.Debug("Debug log");

            int messages = logger.DataContainer.LogMessages.Count();
            // messages == 2
        }
    }
}
```
