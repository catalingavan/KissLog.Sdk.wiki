```csharp
public class KissLogApiListener : ILogListener
```

**NuGet Package** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [KissLog](https://www.nuget.org/packages/KissLog.Apis.v1/) <br>
**Namespace** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; KissLog.Apis.v1.Listeners

KissLogApiListener represents a log listener which saves the log messages to KissLog cloud / on-premises.

Contents

* [Constructor](KissLogApiListener#Constructor)
* [Usage](KissLogApiListener#Usage)

## Constructor

```csharp
public class KissLogApiListener(KissLog.Apis.v1.Auth.Application application)
```

**Parameters**

1. `KissLog.Apis.v1.Auth.Application` application <br>
   Application identifier found on Application Configuration page

## Usage

```csharp
KissLogConfiguration.Listeners.Add(new KissLogApiListener(new KissLog.Apis.v1.Auth.Application(
        "Organization ID",
        "Application ID")
    )
);
```

---

### Related references

* [ILogListener](ILogListener) - component used to persist the logs