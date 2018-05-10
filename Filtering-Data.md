By extending the `LogListenerParser`, you can specify, for each ILogListener, what data to log - if any at all.

You can create almost any logic you need. Here are some examples, from which you can adapt.

### Logging only exceptions

In this example, the ILogListener will not log the data if the request was successful.

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    MinimumResponseHttpStatusCode = 400
});
```

### Ignoring the request based on Url

In this example, the ILogListener will not log the data if the Request Url contains `/api/companies/`

```
KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = new LogListenerParser
    {
        UrlsToIgnore = new List<string> { "/api/companies/" }
    },
});
```
### Ignoring the request based on Response Content-Type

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

### Obfuscating data

In this example, if one of the request parameters contains the key `X-ApiSecret`, the value will be obfuscated.

```
var parser = new LogListenerParser();
parser.KeysToObfuscate.Add("X-ApiSecret");

KissLogConfiguration.Listeners.Add(new LocalTextFileListener
{
    Parser = parser
});
```

### Creating a custom LogListenerParser

In this example, if the request Url contains `/api/companies/`, and is not an exception, the data won't be persisted.

```
namespace MyApplication.AspNetCore.Listeners
{
    public class CustomListenerParser : LogListenerParser
    {
        public override bool ShouldLog(WebRequestProperties webRequestProperties, ILogListener logListener)
        {
            if (webRequestProperties.Url.PathAndQuery.ToLowerInvariant().StartsWith("/api/companies/"))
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