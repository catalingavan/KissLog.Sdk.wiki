| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog | KissLog |

```csharp
public interface ILogListener
{
    int MinimumResponseHttpStatusCode { get; set; }
    LogLevel MinimumLogMessageLevel { get; set; }
    LogListenerParser Parser { get; }

    void OnFlush(FlushLogArgs args);
}
```

ILogListener represents the component used by KissLog to persist the logs.

Implementing this contract, developers can create custom output locations for the log messages.