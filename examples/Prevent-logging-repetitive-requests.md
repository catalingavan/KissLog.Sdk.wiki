If you have a web application which regulary executes a repetitive request, such as ``/api/healthcheck``, logging this event every time would be redundant, as well as it will pollute the logs output (such as a file listener or even kisslog.net cloud listener).

