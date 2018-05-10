Logging only Exceptions is not always a complete solution.

Inconsistent application behaviour can be determined by observing all the requests, in general.

KissLog captures all the information for a specific `HttpRequest`, regardless if it was successful or not.

You have the possibility to persist only _successful requests_, or _unsuccessfully requests_, or _all requests_.

When [TODO: persisting the logs](https://github.com/catalingavan/KissLog-net/wiki), you will have access to the following information:

| General | Request | Response | Log Messages |
| :--- | :--- | :--- | :--- |
| UserAgent <br> HttpMethod <br> Uri <br> IP Address <br> MachineName <br> StartTime <br> EndTime <br>Duration | Headers <br> Cookies <br> QueryString <br> FormData <br> InputStream <br> ServerVariables <br> Claims | HttpStatusCode <br> Headers | _log messages_ <br> _Exceptions_ |
