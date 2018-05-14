[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ How it Works \ **Exceptions Handling**

## Capturing Exceptions

KissLog captures automatically all the unhandled exceptions for a web application.

By following the [Install instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-Instructions), specific `.NET` hooks are integrated in the application:

- AspNetCore <br>`KissLogMiddleware`

- AspNet Mvc <br>`KissLogHttpModule : IHttpModule` <br> `KissLogWebMvcExceptionFilterAttribute : HandleErrorAttribute`

- AspNet WebApi <br>`KissLogHttpModule : IHttpModule` <br> `KissLogWebApiExceptionFilterAttribute : ExceptionFilterAttribute` 

## Exception Details

When an exception is logged, `ex.InnerException` and `ex.GetBaseException()` are automatically logged, recursively (infinite loop is handled).

However, there are situations when the exception itself does not contain all the details you need.

A common example is when `EntityFramework` throws `DbEntityValidationException` exception.

[DbEntityValidationException - How can I easily tell what caused the error?](https://stackoverflow.com/questions/15820505/dbentityvalidationexception-how-can-i-easily-tell-what-caused-the-error)

> System.Data.Entity.Validation.DbEntityValidationException: Validation failed for one or more entities. See 'EntityValidationErrors' property for more details.

When you need to log more info about the captured exception, you can use `KissLogConfiguration.AppendExceptionDetails` callback.

By modifying `AppendExceptionDetails` callback, you have access to the exception, and you can append additional information at the generated log message.

Example:

```csharp
KissLogConfiguration.AppendExceptionDetails = (Exception ex) =>
{
    if (ex is DbEntityValidationException dbException)
    {
        IEnumerable<DbValidationError> errors = dbException.EntityValidationErrors.SelectMany(p => p.ValidationErrors);

        StringBuilder sb = new StringBuilder();
        sb.AppendLine("DbEntityValidationException:");

        foreach (var error in errors)
        {
            sb.AppendLine($"Field: {error.PropertyName}, Error: {error.ErrorMessage}");
        }

        return sb.ToString();
    }

    return null;
};
```