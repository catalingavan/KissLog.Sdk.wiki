[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **LocalTextFileListener**

## LocalTextFileListener

`LocalTextFileListener` is the built-in listener which saves the log messages to local text files.

To use it, you'll have to provide an [ITextFormatter](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ITextFormatter) instance, and specify the `logs` directory path.

Like any other Listener, you have the flexibility to [filter what data](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data) gets persisted.

```csharp
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        KissLogConfiguration.Listeners.Add(
            new LocalTextFileListener(
                new TextFileFormatter(),    // ITextFormatter
                Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Logs")    // Logs directory path
            )
        );
    }
}
```

<br>

`LocalTextFileListener` writes the log messages in a log file created for each date.

```
2018-05-09.log
2018-05-10.log
2018-05-11.log
```

![Text Log output](https://preview.ibb.co/nw9cad/3.png)

<br>

You can change the log file name by overwriting the `Func<string, string> GetFileName`.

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
            {
                GetFileName = (logsDirectoryPath) =>
                {
                    if (Directory.Exists(logsDirectoryPath) == false)
                        Directory.CreateDirectory(logsDirectoryPath);

                    return Path.Combine(logsDirectoryPath, "logs.txt");
                }
            }
        );
    }
}
```