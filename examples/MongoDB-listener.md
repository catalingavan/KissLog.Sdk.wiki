In this example you will create a custom ``ILogListener`` which saves the logs to MongoDB.

A full working example can be found ([here](https://github.com/KissLog-net/KissLog.Sdk/tree/mongodb-example/testApps/examples/MongoDbListenerExample)).

To start, define two entities which will be used to store the events in MongoDB: ``RequestLog`` and ``LogMessage``.

```csharp
using System;
using System.Collections.Generic;

namespace MongoDbListenerExample.MongoDbListener
{
    public class RequestLog
    {
        public string Id { get; private set; }
        public DateTime DateTime { get; set; }
        public string UserAgent { get; set; }
        public string HttpMethod { get; set; }
        public string AbsoluteUri { get; set; }
        public double DurationInMilliseconds { get; set; }
        public IEnumerable<KeyValuePair<string, string>> RequestHeaders { get; set; }
        public int StatusCode { get; set; }
        public IEnumerable<KeyValuePair<string, string>> ResponseHeaders { get; set; }
        public IEnumerable<LogMessage> Messages { get; set; }

        public RequestLog()
        {
            Id = Guid.NewGuid().ToString();
            RequestHeaders = new List<KeyValuePair<string, string>>();
            ResponseHeaders = new List<KeyValuePair<string, string>>();
            Messages = new List<LogMessage>();
        }
    }
}
```

```csharp
using System;

namespace MongoDbListenerExample.MongoDbListener
{
    public class LogMessage
    {
        public string Category { get; set; }
        public DateTime DateTime { get; set; }
        public string LogLevel { get; set; }
        public string Message { get; set; }
    }
}
```