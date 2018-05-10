## LogListenerParser

LogListenerParser is the component integrated in [ILogListener](https://github.com/catalingavan/KissLog-net/wiki/Components-:-ILogListener), which allows you to filter, obfuscate, remove or modify the data before it gets persisted.

You can extend the default `LogListenerParser`, in order to apply extra logic for your Listeners.

By default, LogListenerParser:
- ignores `browserLink` url
- ignores `text/javascript` and `text/css` Content-Type
- obfuscates `Password` keys (if any were found)


## Examples

- Persisting only exceptions

In this example, the ILogListener will not log the data if the request was successful.

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    MinimumResponseHttpStatusCode = 400
});
```

- Ignoring the request based on Url

In this example, the ILogListener will not log the data if the Request Url contains `/swagger/` or `browserLink`

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = new LogListenerParser
    {
        UrlsToIgnore = new List<string> { "/swagger/", "browserLink" }
    },
});
```

- Ignoring the request based on Response Content-Type

In this example, if the Response Content-Type header contains `text/javascript` or `text/css`, the data won't be persisted.

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = new LogListenerParser
    {
        ContentTypesToIgnore = new List<string> { "text/javascript", "text/css" }
    },
});
```

- Creating a custom LogListenerParser

In this example, if the request Url contains `/swagger/`, and is not an exception, the data won't be persisted.

```
namespace MyApplication.AspNetCore.Listeners
{
    public class CustomListenerParser : LogListenerParser
    {
        public override bool ShouldLog(WebRequestProperties webRequestProperties, ILogListener logListener)
        {
            if (webRequestProperties.Url.PathAndQuery.ToLowerInvariant().StartsWith("/swagger/"))
            {
                if ((int) webRequestProperties.Response.HttpStatusCode < 400)
                    return false;
            }

            return base.ShouldLog(webRequestProperties, logListener);
        }
    }
}
```

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = new CustomListenerParser(),
});
```

- Obfuscating specific parameters

In this example, if one of the request parameters contains the key `X-ApiSecret`, the value will be obfuscated.

```
var parser = new LogListenerParser();
parser.KeysToObfuscate.Add("X-ApiSecret");

KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = parser
});
```