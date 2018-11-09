In the following example, we will create a log listener which saves the log messages to local text files.

**Contents**

* [Create ITextFormatter](Local-text-files-output#Create-ITextFormatter)
* [Register the listener](Local-text-files-output#Register-the-listener)

#### Create ITextFormatter

First, we implement the [ITextFormatter](ITextFormatter) interface, where we define the text format of the log messages.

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

#### Register the listener

Finally, we register the built-in [LocalTextFileListener](LocalTextFileListener) listener.

All the log files will be saved under `~/Logs` directory.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(
        new LocalTextFileListener(
            new MyTextFormatter(),
            Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs")
        )
    );
}
```

### Related references

* [ITextFormatter](ITextFormatter) - defines the text format of the log files
* [LocalTextFileListener](LocalTextFileListener) - Local text files listener