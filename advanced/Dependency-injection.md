## Scoped lifetime

``Logger`` has a scoped lifetime.

All the events (messages) created are saved in-memory, and are flushed when ``Logger.NotifyListeners()`` is executed.

