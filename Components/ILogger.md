```csharp
public interface ILogger
```

**NuGet Package** [KissLog](https://www.nuget.org/packages/KissLog/) <br>
**Namespace** KissLog

ILogger represents the principal component used to write log messages.

Contents

* [Log levels](ILogger#Log-levels)
* [Log arguments](ILogger#Log-arguments)
* [Logging files](ILogger#Logging-files)
* [Acquiring ILogger instance](ILogger#Acquiring-ILogger-instance)

## Log levels

ILogger exposes all the log levels defined and used by [.NET Framework](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-2.1#log-level) and other similar third-party logging providers.

| Level | Usage |
| --- | --- |
| Trace | `_logger.Trace("Database connection opened");` |
| Debug | `_logger.Debug("Two factor authentication started");` |
| Information | `_logger.Info($"Recover password email sent for email {emailAddress}");` |
| Warning | `_logger.Warn($"Cache entry for {key} was not found");` |
| Error | `_logger.Error($"User with Id = {userId} was not found");` <br> `_logger.Error(ex);` |
| Critical | `_logger.Critical("There is not enough space on the disk. Save failed.");` |

## Log arguments

Each log method accepts multiple arguments overloads.

| Argument | Usage |
| --- | --- |
| string | `_logger.Info("String value");` |
| object | `_logger.Warn(new { Id = 10, Price = 100.4M, Name = "Product 1" });` |
| System.Exception | `_logger.Error(ex);` |
| Args | `_logger.Dubug(new Args("Creating product", 30, product));` |

## Logging files

ILogger exposes methods which allows developers to save blob content as files.

When a file is logged, a temporary copy is created. The original file is not altered or referenced.

The temporary files are automaticaly discarded at the end of the Http Request.

| Argument | Usage |
| --- | --- |
| `byte[]` content | `byte[] archive = System.IO.File.ReadAllBytes(@"C:\Files\bootstrap.zip");` <br> `_logger.LogAsFile(archive, "Bootstrap.zip");` |
| `string` content | `string xml = System.IO.File.ReadAllText(@"C:\Files\cd_catalog.xml");` <br> `_logger.LogAsFile(xml, "Catalog.xml");` |
| filePath | `string path = @"C:\Users\demousr\Downloads\Invoice-16-11-2017.pdf";` <br> `_logger.LogFile(path, "Invoice.pdf");` |

## Acquiring ILogger instance

An ILogger instance is created automatically per each Http Request.

To retreive the ILogger instance, use one of the build-in Factory methods.

Calling **LoggerFactory.GetInstance()** multiple times will return the same ILogger instance per Http Request.

| Framework | Usage |
| --- | --- |
| AspNet Core | ILogger logger = KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor); |
| AspNet WebApi | ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance(); |
| AspNet Mvc | ILogger logger = KissLog.AspNet.Web.LoggerFactory.GetInstance(); |

> ILogger can be integrated using [Dependency Injection](Dependency-Injection), and, in most of the situations, you won't need to create the ILogger instance manually.
