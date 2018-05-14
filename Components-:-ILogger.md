[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ Components \ **ILogger**

## ILogger

ILogger is the principal component used to store log messages, including exceptions.

In a web application (AspNet Mvc, WebApi, AspNetCore), the ILogger instance is created and shared per HttpRequest.
All the log messages captured for a particular request, are stored under this instance.

To access the instance of the ILogger, you use any of the following Factory methods, depending on what framework the application is built.

- AspNet Core

```csharp
ILogger logger = KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor);

logger.Debug("Hello world");
```

- AspNet Mvc / AspNet WebApi

```csharp
ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();

logger.Debug("Hello world");
```

- Windows Services / Console applications

```csharp
ILogger logger = KissLog.WindowsApplication.LoggerFactory.CreateLogger();

logger.Debug("Hello world");
```

Always create the `ILogger` instance using the specified Factory methods.

> KissLog can be easily integrated using [IoC containers](https://github.com/catalingavan/KissLog-net/wiki/IoC), and, in most of the situations, you won't need to create the ILogger instance manually.

## Multiple ILoggers

An ILogger instance is created and shared per `HttpRequest`.

Requesting multiple times the ILogger using the Factory methods, will always return the same ILogger instance.

You can create multiple ILogger instances, by specifying different `categoryName` arguments for Factory methods.

```csharp
ILogger logger = LoggerFactory.GetInstance("Authentication");
logger.Debug("authentication specific messages");

ILogger logger = LoggerFactory.GetInstance("Billing");
logger.Debug("billing specific messages");
```

Doing so, you can group / categorize log messages per ILogger instance.

When the Listeners are notified, they will receive the log messages, grouped per category, from all the ILogger instances created.