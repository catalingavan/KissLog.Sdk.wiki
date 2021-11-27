KissLog supports various configuration options using the ``KissLogConfiguration.Options`` configuration object.

```csharp
KissLogConfiguration.Options
    .AppendExceptionDetails((Exception ex) =>
    {
        if (ex is DivideByZeroException zeroDivisionEx)
            return ">>> Should check if the denominator is zero before dividing";

        return null;
    });
```

![AppendExceptionDetails](images/AppendExceptionDetails.png)

_An example of using ``AppendExceptionDetails`` to log Entity Framework validation exceptions can be found [here](Entity-Framework-validation)._

## Configuration options

- [AppendExceptionDetails](#AppendExceptionDetails)
- [ShouldLogRequestHeader](#ShouldLogRequestHeader)
- [ShouldLogRequestCookie](#ShouldLogRequestCookie)
- [ShouldLogFormData](#ShouldLogFormData)
- [ShouldLogServerVariable](#ShouldLogServerVariable)
- [ShouldLogClaim](#ShouldLogClaim)
- [ShouldLogInputStream](#ShouldLogInputStream)
- [ShouldLogResponseHeader](#ShouldLogResponseHeader)
- [ShouldLogFormData](#ShouldLogFormData-1) (for http request)
- [ShouldLogInputStream](#ShouldLogInputStream-1) (for http request)
- [ShouldLogResponseBody](#ShouldLogResponseBody)

### AppendExceptionDetails

Gets executed for every logged "System.Exception". The result will be appended to the log message.

```csharp
KissLogConfiguration.Options
    .AppendExceptionDetails((Exception ex) =>
    {
        if(ex is DivideByZeroException zeroDivisionEx)
            return "Should check if the denominator is zero before dividing";

        return null;
    });
```

### ShouldLogRequestHeader

Determines if a request header item should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogRequestHeader((OptionsArgs.LogListenerHeaderArgs args) =>
    {
        if (args.HeaderName == "X-JWT-Token" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogRequestCookie

Determines if a cookie item should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogRequestCookie((OptionsArgs.LogListenerCookieArgs args) =>
    {
        if (args.CookieName.StartsWith(".AspNetCore.") && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogFormData

Determines if a request form data item should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogFormData((OptionsArgs.LogListenerFormDataArgs args) =>
    {
        if (args.FormDataName == "password" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogServerVariable

Determines if a server variable item should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogServerVariable((OptionsArgs.LogListenerServerVariableArgs args) =>
    {
        if (args.ServerVariableName == "HTTP_COOKIE" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogClaim

Determines if a claim should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogClaim((OptionsArgs.LogListenerClaimArgs args) =>
    {
        if (args.ClaimType == "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/thumbprint" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogInputStream

Determines if request payload should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogInputStream((OptionsArgs.LogListenerInputStreamArgs args) =>
    {
        if (args.HttpProperties.Request.Url.LocalPath == "/api/admin/setTokens" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogResponseHeader

Determines if a response header item should be captured by a log listener. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogResponseHeader((OptionsArgs.LogListenerHeaderArgs args) =>
    {
        if (args.HeaderName == "X-API-Key" && args.Listener is RequestLogsApiListener)
            return false;

        return true;
    });
```

### ShouldLogFormData

Determines if the request form data should be captured or not. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogFormData((HttpRequest httpRequest) =>
    {
        if (httpRequest.Url.LocalPath == "/Checkout/MakePayment")
            return false;

        return true;
    });
```

### ShouldLogInputStream

Determines if the request payload should be captured or not. Default ``true``.

```csharp
KissLogConfiguration.Options
    .ShouldLogInputStream((HttpRequest httpRequest) =>
    {
        if (httpRequest.Url.LocalPath == "/api/html-to-pdf")
            return false;

        return true;
    });
```

### ShouldLogResponseBody

Determines if the response body should be captured or not. Default ``true`` when Content-Type is "application/json".

```csharp
KissLogConfiguration.Options
    .ShouldLogResponseBody((HttpProperties httpProperties) =>
    {
        if (httpProperties.Response.StatusCode >= 400 && httpProperties.Request.Url.LocalPath == "/Checkout/Payment")
            return true;

        return true;
    });
```

## Configuration example

A real use-case example of using ``AppendExceptionDetails`` handler:

```csharp
using KissLog;
using KissLog.Listeners.FileListener;
using System;

namespace ConsoleApp_NetFramework
{
    class Program
    {
        static void Main(string[] args)
        {
            KissLogConfiguration.Options
                .AppendExceptionDetails((Exception ex) =>
                {
                    if (ex is DivideByZeroException zeroDivisionEx)
                        return ">>> Should check if the denominator is zero before dividing";

                    return null;
                });

            KissLogConfiguration.Listeners
                .Add(new LocalTextFileListener("logs", FlushTrigger.OnFlush));

            var logger = new Logger(url: "Program/Main");

            int a = 10, b = 0;
            logger.Debug($"Preparing to divide {a} to {b}");

            try
            {
                Console.WriteLine(a / b);
            }
            catch (Exception ex)
            {
                logger.Error(ex);
                throw;
            }
            finally
            {
                Logger.NotifyListeners(logger);
            }
        }
    }
}
```

![AppendExceptionDetails](images/AppendExceptionDetails.png)
