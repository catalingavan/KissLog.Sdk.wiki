## KissLog.net

KissLog goal is to create a lightweight, adaptive and straightforward solution to integrate logging and error handling in .NET applications.

### Install instructions
* [AspNetCore](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)
* [AspNet Mvc](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.Mvc)
* [AspNet WebApi](https://github.com/catalingavan/KissLog/wiki/Install-AspNet.WebApi)

### Basic usage

```
public class MyService
{
    private readonly ILogger _logger;
    public MyService(ILogger logger)
    {
        _logger = logger;
    }
	
    public Bar()
    {
        _logger.Info("Info message");
		
        _logger.Debug(new { EmailAddress = "user@example.com" });
		
        _logger.Warn(new Args("Product price is too high", 100.6m));
		
        try
        {
            // code
        }
        catch(Exception ex)
        {
            _logger.Error(ex);
        }
    }
}
```