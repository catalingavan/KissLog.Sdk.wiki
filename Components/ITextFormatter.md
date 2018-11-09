```csharp
public interface ITextFormatter
{
    string Format(LogMessage logMessage);
    string Format(WebRequestProperties webRequestProperties);
}
```

**NuGet Package** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [KissLog](https://www.nuget.org/packages/KissLog/) <br>
**Namespace** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; KissLog.Listeners

ITextFormatter interface defines the text format of the log files.

This interface is used by [LocalTextFileListener](LocalTextFileListener).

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

---

### Related references

* [LocalTextFileListener](LocalTextFileListener) - Local text files listener