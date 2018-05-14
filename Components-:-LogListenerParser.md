[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **LogListenerParser**

## LogListenerParser

LogListenerParser is the component integrated in [ILogListener](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ILogListener), which allows you to filter, obfuscate, remove or modify the data before it gets persisted.

You can extend the default `LogListenerParser`, in order to apply extra logic for your Listeners.

By default, LogListenerParser:
- ignores `browserLink` url
- ignores `text/javascript` and `text/css` Content-Type
- obfuscates `Password` keys (if any were found)

A LogListenerParser is assigned to an ILogListener, trough `Parser` property.

```csharp
public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        KissLogConfiguration.Listeners.Add(new LocalTextFileListener
        {
            Parser = new LogListenerParser()
        });
    }
}
```

You can find [some examples](https://github.com/catalingavan/KissLog-net/wiki/Filtering-Data) of how you can extend the default functionality.