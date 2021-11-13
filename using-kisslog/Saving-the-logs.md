KissLog saves the logs using log listeners, which are responsible of persisting the log events to an output location, such as a file or a database storage.

Listeners are registered at application startup using the ``KissLogConfiguration.Listeners`` configuration object.

```csharp
static void Main(string[] args)
{
    KissLogConfiguration.Listeners
        .Add(new MongoDbLogListener("mongodb://localhost:27017"))
        .Add(new LocalTextFileListener("logs", FlushTrigger.OnFlush));

    var logger = new Logger();
    logger.Info("Hey!");

    Logger.NotifyListeners(logger);
}
```

