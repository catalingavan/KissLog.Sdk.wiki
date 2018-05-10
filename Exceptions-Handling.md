### Capturing Exceptions

KissLog captures automatically all the unhandled exceptions for a web application, by using `.NET` specific hooks.

By following the [Install instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-AspNet.WebApi), these hooks are integrated in the application.

- AspNetCore: <br>`KissLogMiddleware` Middleware

- AspNet Mvc: <br>`KissLogHttpModule` IHttpModule and `KissLogWebMvcExceptionFilterAttribute` HandleErrorAttribute

- AspNet WebApi: <br>`KissLogHttpModule` IHttpModule and `KissLogWebApiExceptionFilterAttribute` ExceptionFilterAttribute