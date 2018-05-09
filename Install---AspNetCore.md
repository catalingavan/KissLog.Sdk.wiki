1. Install NuGet package **KissLog.AspNetCore**

`PM> Install-Package KissLog.AspNetCore`

2. Update **Startup.cs**

```
using MyApplication.AspNetCore;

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
