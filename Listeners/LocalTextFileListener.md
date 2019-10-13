```csharp
namespace KissLog.Listeners
{
    public class LocalTextFileListener : ILogListener
    {
        public LocalTextFileListener(string logsDirectoryFullPath);
        public LocalTextFileListener(ITextFormatter textFormatter, string logsDirectoryFullPath);

        public FlushTrigger FlushTrigger { get; set; }
    }
}
```

LocalTextFileListener saves the logs on local text files.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new LocalTextFileListener(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs"))
    {
        FlushTrigger = FlushTrigger.OnFlush // OnFlush | OnMessage
    });
}
```

### Constructor

#### LocalTextFileListener(string logsDirectoryFullPath)

#### LocalTextFileListener(ITextFormatter textFormatter, string logsDirectoryFullPath)

### Properties

#### enum FlushTrigger

(default: `FlushTrigger.OnFlush`) determines when the log messages should be written to file

- `FlushTrigger.OnFlush` - writes the logs at the end of the HTTP request

- `FlushTrigger.OnMessage` - writes the logs as soon as they are created

---

Related references

- [ITextFormatter](ITextFormatter) - defines the text format of the log files
- [ILogListener](ILogListener) - component used by KissLog to save the logs
- [KissLogApiListener](KissLogApiListener) - saves the logs to KissLog.net cloud / on-premises
- [Custom output](Custom-output) - create custom log listeners
