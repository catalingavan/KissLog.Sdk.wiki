[Home](https://github.com/catalingavan/KissLog-net/wiki/Home) \ [Install Instructions](https://github.com/catalingavan/KissLog-net/wiki/Install-Instructions) \ **AspNetCore**

[View sample application](https://github.com/catalingavan/KissLog-net-samples/tree/master/KissLog.Samples.AspNetCore)

**Installation steps**

On the AspNetCore project (host)

1. Install NuGet package **KissLog.AspNetCore**

`PM> Install-Package KissLog.AspNetCore`

2. Update **Startup.cs**

```csharp
using MyApplication.AspNetCore;
using KissLog;
using KissLog.AspNetCore;

public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // register dependencies
        services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
	services.AddScoped<ILogger>((context) =>
	{
            IHttpContextAccessor httpContextAccessor = context.GetService<IHttpContextAccessor>();
            return KissLog.AspNetCore.LoggerFactory.GetInstance(httpContextAccessor);
	});
		
        // Add framework services.
        services.AddMvc();
    }
	
    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
		
        app.UseStaticFiles();	   
		
	app.UseSession();
		
	// register KissLog middleware
	// make sure it is added after Session and StaticFiles
	app.UseKissLogMiddleware();
		
        app.UseMvc(routes =>
        {
            routes.MapRoute(
                name: "default",
                template: "{controller=Home}/{action=Index}/{id?}");
        });
    }
}
```

3. Accessing **ILogger** from Controller and/or services
> Because ILogger is registered using IoC, you can retrieve it using constructor injection in any class

```csharp
using Microsoft.AspNetCore.Mvc;
using KissLog;

namespace MyApplication.AspNetCore.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;
        public HomeController(ILogger logger)
        {
            _logger = logger;
        }

        public IActionResult Index()
        {
            _logger.Info("Hello World! from AspNet Core application");
            return View();
        }
    }
}
```

That's all. For next step, [add a log listener](https://github.com/catalingavan/KissLog-net/wiki/Listeners).