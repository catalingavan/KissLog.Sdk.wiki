| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog | KissLog |

```csharp
public class LogListenerParser
{
    public virtual bool ShouldLog(FlushLogArgs args, ILogListener logListener);
    public virtual bool ShouldLog(LogMessage logMessage, ILogListener logListener);
    public virtual void AlterDataBeforePersisting(FlushLogArgs args);
}
```

LogListenerParser is the component used by [ILogListener](Logs-Output#ILogListener) to determine if a request should be logged or not.

Developers can extend this class and apply custom rules for a log listeners.