# ILogger

ILogger represents the principal component used to write log messages.

## Acquiring ILogger instance

An ILogger instance is created automatically per each Http Request.

To retreive the ILogger instance, use one of the build-in Factory methods.

Calling **LoggerFactory.GetInstance()** multiple times will return the same ILogger instance per Http Request.