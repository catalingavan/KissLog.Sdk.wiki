# ILogger

| NuGet Package | Namespace |
| --- | --- |
| KissLog | KissLog |

```C
public interface ILogger
```

ILogger represents the principal component used to write log messages.

Contents

* [Acquiring ILogger instance](ILogger#Acquiring-ILogger-instance)

## Acquiring ILogger instance

An ILogger instance is created automatically per each Http Request.

To retreive the ILogger instance, use one of the build-in Factory methods.

Calling **LoggerFactory.GetInstance()** multiple times will return the same ILogger instance per Http Request.

| Framework | Usage |
| --- | --- |
| AspNet Core | `ILogger logger = KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor);` |
| AspNet WebApi | `ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();` |
| AspNet Mvc | `ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance();` |

> ILogger can be easily integrated using Dependency Injection, and, in most of the situations, you won't need to create the ILogger instance manually.