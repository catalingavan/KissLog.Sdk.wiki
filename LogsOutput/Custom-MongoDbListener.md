In the following example, we will create a custom [ILogListener](ILogListener) which saves the log messages to MongoDb database.

To start, we will define two entities which will store the logs data, respectively **RequestLog** and **Message**.

```csharp
namespace MyApplication.Models
{
    public class RequestLog
    {
        public string Id { get; private set; }
        public DateTime DateTime { get; set; }
        public string UserAgent { get; set; }
        public string HttpMethod { get; set; }
        public string AbsoluteUri { get; set; }
        public double DurationInMilliseconds { get; set; }

        public IEnumerable<Message> Messages { get; set; }

        public RequestLog()
        {
            Id = Guid.NewGuid().ToString();
            Messages = new List<Message>();
        }
    }
}
```

```csharp
namespace MyApplication.Models
{
    public class Message
    {
        public string Category { get; set; }
        public DateTime DateTime { get; set; }
        public string LogLevel { get; set; }
        public string LogMessage { get; set; }
    }
}
```

Next, we create the `MongoDbContext`, which will help us query the MongoDb database.

```csharp
using MongoDB.Driver;
using MyApplication.Models;

namespace MyApplication.MongoDb
{
    public class MongoDbContext
    {
        private readonly IMongoDatabase _db;
        public MongoDbContext()
        {
            var mongoClient = new MongoClient("mongodb://localhost:27017");
            _db = mongoClient.GetDatabase("CustomLogsDatabase");
        }

        // we define a "RequestLog" collection
        public IMongoCollection<RequestLog> RequestLogs => _db.GetCollection<RequestLog>("RequestLog");
    }
}
```

Finally, we create the `MongoDbListener`, which will save the log messages to MongoDb.

```csharp
using MyApplication.Models;
using MyApplication.MongoDb;
using KissLog;
using KissLog.Web;
 
namespace MyApplication
{
    public class MongoDbListener : ILogListener
    {
        public int MinimumResponseHttpStatusCode { get; set; } = 0;
        public LogLevel MinimumLogMessageLevel { get; set; } = LogLevel.Trace;
        public LogListenerParser Parser { get; set; } = new LogListenerParser();

        public void OnBeginRequest(HttpRequest httpRequest, ILogger logger)
        {
            // do nothing
        }

        public void OnMessage(LogMessage message, ILogger logger)
        {
            // do nothing
        }

        public void OnFlush(FlushLogArgs args, ILogger logger)
        {
            var logMessages = args.MessagesGroups.SelectMany(p => p.Messages).OrderBy(p => p.DateTime).ToList();

            // create the entities
            RequestLog requestLog = ToModel(args.WebProperties);
            requestLog.Messages = logMessages.Select(p => ToModel(p)).ToList();

            // save the entities to MongoDb
            MongoDbContext dbContext = new MongoDbContext();
            dbContext.RequestLogs.InsertOne(requestLog);
        }

        private Message ToModel(LogMessage logMessage)
        {
            return new Message
            {
                Category = logMessage.CategoryName,
                DateTime = logMessage.DateTime,
                LogLevel = logMessage.LogLevel.ToString(),
                LogMessage = logMessage.Message
            };
        }

        private RequestLog ToModel(WebProperties webProperties)
        {
            HttpRequest request = webProperties.Request;
            HttpResponse response = webProperties.Response;

            double durationInMs = (response.EndDateTime - request.StartDateTime).TotalMilliseconds;

            return new RequestLog
            {
                UserAgent = request.UserAgent,
                HttpMethod = request.HttpMethod,
                AbsoluteUri = request.Url.AbsoluteUri,
                DurationInMilliseconds = durationInMs
            };
        }
    }
}
```

Last step is to register the new MongoDbListener.

```csharp
protected void Application_Start()
{
    KissLogConfiguration.Listeners.Add(new MongoDbListener());
}
```

Checking the MongoDb, we can see the persisted log messages.

![MongoDb logs](https://kisslog.net/Content/images/documentation/MongoDbListener-Output.png "MongoDb logs")

Related references

- [ILogListener](ILogListener) - component used by KissLog to save the logs
- [KissLogApiListener](KissLogApiListener) - saves the logs to KissLog.net cloud / on-premises
- [LocalTextFileListener](LocalTextFileListener) - saves the logs on local text files
