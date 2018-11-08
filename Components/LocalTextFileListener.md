| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog | KissLog.Listeners |

```csharp
public class LocalTextFileListener : ILogListener
```

LocalTextFileListener represents a log listener which saves the log messages on text files.

Contents

* [Constructor](LocalTextFileListener#Constructor)
* [Usage](LocalTextFileListener#Usage)

## Constructor

```csharp
public class LocalTextFileListener(ITextFormatter formatter, string logsDirectoryPath)
```

**Parameters**

1. `ITextFormatter` formatter <br>
   Instance of [ITextFormatter](ITextFormatter) interface, used to format the log messages

2. `string` logsDirectoryPath <br>
   Full path of the Directory where the log files will be saved

## Usage

```csharp
KissLogConfiguration.Listeners.Add(
    new LocalTextFileListener(
        new MyTextFormatter(),
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs")
    )
);
```