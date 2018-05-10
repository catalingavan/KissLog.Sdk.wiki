Logging only Exceptions is not always a complete solution.

Inconsistent application behaviour can be identified by observing requests frequency, time to execute, input parameters, authenticated user, and others.

KissLog captures all the information for a specific `HttpRequest`, regardless if it was successful or not.

All the log messages are saved per `HttpRequest`. When reading log messages, you will also have access to other useful information, like:

| General | Request | Response |
| :--- | :--- | :--- |
| UserAgent <br> HttpMethod <br> Uri <br> IP Address <br> MachineName <br> StartTime <br> EndTime <br>Duration | Headers <br> Cookies <br> QueryString <br> FormData <br> InputStream <br> ServerVariables <br> Claims | HttpStatusCode <br> Headers |
