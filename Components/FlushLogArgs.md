| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog | KissLog |

```csharp
public class FlushLogArgs
{
    // StartDateTime, EndDateTime, Uri, Claims, Headers, Request properties, Response properties
    public WebRequestProperties WebRequestProperties { get; }

    // Log messages
    public IEnumerable<LogMessagesGroup> MessagesGroups { get; }

    // Last error captured - if any
    public string ErrorMessage { get; }

    // Logged files
    public IEnumerable<LoggerFile> Files { get; }
}
```

FlushLogArgs holds all the information captured by KissLog for an Http Request.

This argument is provided for log listeners, when implementing the `OnFlush()` method.