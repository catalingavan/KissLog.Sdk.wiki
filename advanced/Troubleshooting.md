When KissLog behaves unexpectedly, in most of the cases there is a misalignment with the configuration.

Depending on the behavior, there are several troubleshooting steps that you can follow.

As a first step, read the KissLog internal logs, as they might contain useful information such as configuration warnings or HTTP exceptions.

```csharp
KissLogConfiguration.InternalLog = (string message) =>
{
    Debug.WriteLine(message);
};
```

## 1. "No data received" on kisslog.net 

a) Make sure the ``RequestLogsApiListener`` listener is registered. If necessary, use a breakpoint.

b) Use the api key values directly instead of reading them from the configuration file (appsettings.json / web.config). 

```csharp
private static void ConfigureKissLog()
{
    string organizationId = "87a5d367-96b2-4a8a-927a-0988625e2b3d";
    string applicationId = "cb5b9a65-74d0-4cc8-8566-32e4a9f8e63f";
    string apiUrl = "https://api.kisslog.net";

    KissLogConfiguration.Listeners
        .Add(new RequestLogsApiListener(new Application(organizationId, applicationId))
        {
            ApiUrl = apiUrl
        });
}
```
![kisslog.net api keys](images/kisslog-ApiKeys.png)

c) Are you using a Console application? If yes, make sure you set the ``UseAsync`` property to ``false``.

```csharp
private static void ConfigureKissLog()
{
    KissLogConfiguration.Listeners
        .Add(new RequestLogsApiListener(new Application("87a5d367-96b2-4a8a-927a-0988625e2b3d", "cb5b9a65-74d0-4cc8-8566-32e4a9f8e63f"))
        {
            ApiUrl = "https://api.kisslog.net",
            UseAsync = false
        });
}
```

d) Check the network access to "https://api.kisslog.net".

If none of the steps above work, please [create a ticket](https://github.com/KissLog-net/KissLog.Sdk/issues).

