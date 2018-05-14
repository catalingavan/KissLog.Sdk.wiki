[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **ITextFormatter**

## ITextFormatter

ITextFormatter is an interface used by [LocalTextFileListener](https://github.com/catalingavan/KissLog-net/wiki/Listeners-:-LocalTextFileListener), to format the log messages output.

```csharp
namespace KissLog
{
    public interface ITextFormatter
    {
        string Format(LogMessage logMessage);
        string Format(WebRequestProperties webRequestProperties);
    }
}
```

There is no built-in formatter provided, because:
- output formats can vary based on personal preferences
- there is work in progress to implement a Template based formatter

<br>

Implementing a `ITextFormatter` is very easy:

```csharp
public class TextFileFormatter : ITextFormatter
{
    public string Format(WebRequestProperties webRequestProperties)
    {
        DateTime startDateTime = webRequestProperties.StartDateTime;
        HttpStatusCode statusCode = webRequestProperties.Response.HttpStatusCode;
        string httpMethod = webRequestProperties.HttpMethod.ToUpper();
        string absoluteUri = webRequestProperties.Url.AbsoluteUri;
        double durationInMs = (webRequestProperties.EndDateTime - webRequestProperties.StartDateTime).TotalMilliseconds;

        StringBuilder sb = new StringBuilder();

        sb.AppendLine();
        sb.AppendLine($"[{startDateTime:dd-MM-yyyy HH:mm:ss}] - {durationInMs}ms");
        sb.AppendLine($"{statusCode} {httpMethod} {absoluteUri}");

        return sb.ToString();
    }

    public string Format(LogMessage logMessage)
    {
        return $"[{logMessage.LogLevel}] {logMessage.Message}";
    }
}
```

Using it in `LocalTextFileListener`

```csharp
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        KissLogConfiguration.Listeners.Add(
            new LocalTextFileListener(
                new TextFileFormatter(),
                Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs")
            )
        );
    }
}
```

Output

![Text Log output](https://preview.ibb.co/nw9cad/3.png)