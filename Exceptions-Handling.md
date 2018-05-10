### Capturing Exceptions

KissLog captures automatically all the unhandled exceptions for a web application.

All the captured exceptions are automatically logged.

By following the [Install instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-AspNet.WebApi), specific `.NET` hooks are integrated in the application:

- AspNetCore <br>`KissLogMiddleware`

- AspNet Mvc <br>`KissLogHttpModule : IHttpModule` <br> `KissLogWebMvcExceptionFilterAttribute : HandleErrorAttribute`

- AspNet WebApi <br>`KissLogHttpModule : IHttpModule` <br> `KissLogWebApiExceptionFilterAttribute : ExceptionFilterAttribute` 