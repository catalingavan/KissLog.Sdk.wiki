| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog | KissLog.Listeners |

```csharp
public interface ITextFormatter
{
    string Format(LogMessage logMessage);
    string Format(WebRequestProperties webRequestProperties);
}
```

ITextFormatter interface defines the string output format of the log messages.

This interface is used by [LocalTextFileListener](LocalTextFileListener) log listener to format the log messages.

Contents

* [Example](ITextFormatter#Example)

## Example

KissLog does not provide a default ITextFormatter, but creating one is trivial.

```csharp
public class MyTextFormatter : ITextFormatter
{
    public string Format(WebRequestProperties webRequestProperties)
    {
        DateTime startDateTime = webRequestProperties.StartDateTime;
        HttpStatusCode statusCode = webRequestProperties.Response.HttpStatusCode;
        string absoluteUri = webRequestProperties.Url.AbsoluteUri;

        StringBuilder sb = new StringBuilder();

        sb.AppendLine();
        sb.AppendLine($"[{startDateTime:dd-MM-yyyy HH:mm:ss}]");
        sb.AppendLine($"{statusCode} {absoluteUri}");

        return sb.ToString();
    }

    public string Format(LogMessage logMessage)
    {
        return $"[{logMessage.LogLevel}] {logMessage.Message}";
    }
}
```