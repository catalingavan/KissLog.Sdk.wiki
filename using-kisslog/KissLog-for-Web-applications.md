For web applications, KissLog shares the same ``Logger`` instance throughout the entire http request (connection).

At the end of the http request, the logger is flushed automatically (you don't need to explicitly use ``Logger.NotifyListeners``).


