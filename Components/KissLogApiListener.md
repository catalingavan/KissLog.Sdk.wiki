| NuGet Package | Namespace |
|  :--- |  :--- |
| KissLog.Apis.v1 | KissLog.Apis.v1.Listeners |

```csharp
public class KissLogApiListener : ILogListener
```

KissLogApiListener represents a log listener which saves the log messages to KissLog cloud / on-premises.

Contents

* [Constructor](KissLogApiListener#Constructor)
* [Usage](KissLogApiListener#Usage)

## Constructor

```csharp
public class KissLogApiListener(string organizationId, string applicationId, string environment)
```

**Parameters**

1. `string` organizationId <br>
   Organization ID identifier found on Application Configuration page

2. `string` applicationId <br>
   Application ID identifier found on Application Configuration page

3. `string` environment (optional) <br>
   The current environment on which the application is running

## Usage

```csharp
KissLogConfiguration.Listeners.Add(
    new KissLogApiListener(
        "Organization ID",
        "Application ID",
        "Production"
    )
);
```