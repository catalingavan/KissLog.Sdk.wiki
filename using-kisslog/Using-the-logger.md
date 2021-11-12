A logger is a simple container which stores the created logs in memory.

To create a logger, simply initialize a new ``Logger`` instance.

```csharp
var logger = new Logger();
logger.Trace("Trace log");

// 1 message
int count = logger.DataContainer.LogMessages.Count();
```

Different loggers keep track of their own log messages.

```csharp
var logger1 = new Logger();
logger1.Trace("Trace log");

var logger2 = new Logger();
logger2.Trace("Trace log");
logger2.Debug("Debug log");

// 1 message
int count1 = logger1.DataContainer.LogMessages.Count();

// 2 messages
int count2 = logger2.DataContainer.LogMessages.Count();
```

Loggers must be flushed at the end of the code execution, so that the registered listeners are notified.

```csharp
var logger = new Logger();
logger.Trace("Trace log");

// flush the logger
Logger.NotifyListeners(logger);
```

## Using ``Logger.Factory``

``Logger.Factory`` is a static class which can be used to manage the creation of Logger instances.

By default, ``Logger.Factory.Get()`` will create a new Logger instance for every invoke.

```csharp
// this is
var logger = Logger.Factory.Get();

// equivalent of this
var logger = new Logger();
```

By updating ``Logger.Factory``, you can control which Logger instance to be returned by ``Logger.Factory.Get()`` method.

This is especially useful when you want to use the same Logger instance throughout the entire application execution (such as console applications).

```csharp
var mainLogger = new Logger();

// update the Logger.Factory and make it always return the "mainLogger" instance
Logger.SetFactory(new LoggerFactory(mainLogger));

// "logger" has the same instance of "mainLogger"
var logger = Logger.Factory.Get();
```


