When KissLog behaves unexpectedly, in most of the cases there is a misalignment with the configuration.

Depending on the behavior, there are several troubleshooting steps that you can follow.

The first step is to read the KissLog internal logs, as they might contain useful information.

```csharp
KissLogConfiguration.InternalLog = (string message) =>
{
    // read the message
    Console.WriteLine(message);
};
```

