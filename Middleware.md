#### In this article

- [What is HTTP Request Pipeline?](#what-is-http-request-pipeline)
- [Middleware](#middleware)
    - [Introduction](#introduction)
    - [Execution order](#execution-order)
- [Write custom ASP.NET Core middleware](#write-custom-aspnet-core-middleware)
    - [Convention-based middleware activation](#convention-based-middleware-activation)
    - [Factory-based middleware activation](#factory-based-middleware-activation)
- [Test ASP.NET Core middleware](https://docs.microsoft.com/en-us/aspnet/core/test/middleware?view=aspnetcore-6.0)
- [References](#references)

# What is HTTP Request Pipeline?
The _HTTP Request Pipeline_ is a mechanism used by ASP.NET Core applications to process the HTTP requests and responses. The individual component that builds the request pipeline are called [_Request Delegates_](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Http.Abstractions/src/RequestDelegate.cs).

`RequestDelegate.cs` source-code →
```
// Licensed to the .NET Foundation under one or more agreements.
// The .NET Foundation licenses this file to you under the MIT license.

namespace Microsoft.AspNetCore.Http;

/// <summary>
/// A function that can process an HTTP request.
/// </summary>
/// <param name="context">The <see cref="HttpContext"/> for the request.</param>
/// <returns>A task that represents the completion of request processing.</returns>
public delegate Task RequestDelegate(HttpContext context);
```
The `RequestDelegate` type represents any `Task` returning method, which has a single parameter of type `HttpContext`. A `RequestDelegate` can therefore operate on the `HttpContext` asynchronously.

# Middleware
- <details>
    <summary><h2>Introduction</h2></summary>

    ASP.NET Core HTTP request handling is achieved by chaining one or more `RequestDelegate` instances together. At a higher level, we often see this as a sequence of middleware components.  
Each middleware component →  
    - Chooses whether to pass the request to the next component in the pipeline.
    - Can perform action before and after the next component in the pipeline.

    When defining a middleware class, one of the main requirements is that it include a method named either `Invoke` or `InvokeAsync`, the later is more commonly used. If you focus on the signature, you will see that it matches the signature of a `RequestDelegate`.
    ```
    using Microsoft.AspNetCore.Http;
    using System.Globalization;
    using System.Threading.Tasks;

    namespace Culture
    {
        public class RequestCultureMiddleware
        {
            private readonly RequestDelegate _next;

            public RequestCultureMiddleware(RequestDelegate next)
            {
                _next = next;
            }

            public async Task InvokeAsync(HttpContext context)
            {
                var cultureQuery = context.Request.Query["culture"];
                if (!string.IsNullOrWhiteSpace(cultureQuery))
                {
                    var culture = new CultureInfo(cultureQuery);

                    CultureInfo.CurrentCulture = culture;
                    CultureInfo.CurrentUICulture = culture;

                }

                //Call the next request-delegate/middleware-component in the pipeline
                //Do work before calling the next delegate
                await _next(context);
                //Do work after "_next" delegate has finished execution
            }
        }
    }
    ```

    The following diagram demonstrates the concept. The thread of execution follows the black arrows.
![Middleware execution](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index/_static/request-delegate-pipeline.png?view=aspnetcore-6.0)

    #### What is an inline-middleware?
    An individual _Request Delegates_ can be specified in-line as an anonymous method (called in-line middleware), or it can be defined in a reusable class.  
    This is done with the help of `IApplicationBuilder` extension methods ([Run](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.runextensions.run), [Use](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.useextensions.use) & [Map](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.mapextensions.map)) provided for configuring the _Request Delegates_.

    ```
    public void Configure(IApplicationBuilder app)
    {
        app.Use(async (context, next) =>
        {
            if (context.Request.Path == "/")
            {
                await context.Response.WriteAsync("Hello World!");
                return;
            }

            await next();
        });
    }
    ```
    #### Use, Run, and Map
    - **Use** → is used to chain multiple request delegates together. The next parameter represents the next delegate in the pipeline. You can short-circuit the pipeline by not calling the next parameter. You can typically perform actions both before and after the next delegate, as the following example demonstrates:
        ```
        app.Use(async (context, next) =>
        {
            //Do work that can write to the Response
            await. next.Invoke();
            //Do logging or other work that doesn't write to Response.
        }
        ```
    - **Run** → is always terminal and terminates the pipeline upon the first encounter during the execution.
    - **Map** → is used as a convention for branching the pipeline. `Map` branches the request pipeline based on matches of the given request path. If the request path starts with the given path, the branch is executed.
        ```
        var builder = WebApplication.CreateBuilder(args);
        var app = builder.Build();
    
        app.Map("/map1", HandleMapTest1);
    
        app.Map("/map2", HandleMapTest2);

        app.Run(async context =>
        {
            await context.Response.WriteAsync("Hello from non-Map delegate. <p>");
        });

        app.Run();

        static void HandleMapTest1(IApplicationBuilder app)
        {
            app.Run(async context =>
            {
                await context.Response.WriteAsync("Map Test 1");
            });
        }

        static void HandleMapTest2(IApplicationBuilder app)
        {
            app.Run(async context =>
            {
                await context.Response.WriteAsync("Map Test 2");
            });
        }
        ```
        The following table shows the requests and responses from `http://localhost:1234` using the preceding code.

        | Request | Response |
        | --- | --- |
        | `localhost:1234` | Hello from non-Map delegate |
        | `localhost:1234/map1` | Map Test 1 |
        | `localhost:1234/map2` | Map Test 2 |
        | `localhost:1234/map3` | Hello from non-Map delegate |

        For more details visit [Branch the middleware pipeline @ MSDN](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0#branch-the-middleware-pipeline).
</details>

- <details>
    <summary><h2>Execution Order</h2></summary>

    The following diagram shows the complete request processing pipeline for ASP.NET Core. We have full control over how to reorder existing middleware or inject new custom middleware based on our scenarios.
![Middleware order](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index/_static/middleware-pipeline.svg?view=aspnetcore-6.0)

    The order that middleware components are added in the `Program.cs` file defines the order in which the middleware components are invoked on requests and the reverse order for the response. The order is **critical** for security, performance, and functionality.

    The **Endpoint** middleware in the preceding diagram executes the filter pipeline for the corresponding app type → MVC or Razor Pages.
![Filter Pipeline](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index/_static/mvc-endpoint.svg?view=aspnetcore-6.0)
</details>

# Write custom ASP.NET Core middleware
- <details>
    <summary><h2>Convention-based middleware activation</h2></summary>

    Middleware is generally encapsulated in a class and exposed with an extension method. Consider the following middleware, which sets the culture for the current request from a query string:
    ```
    public class Startup
    {
        public void Configure(IApplicationBuilder app)
        {
            app.Use(async (context, next) =>
            {
                var cultureQuery = context.Request.Query["culture"];
                if (!string.IsNullOrWhiteSpace(cultureQuery))
                {
                    var culture = new CultureInfo(cultureQuery);

                    CultureInfo.CurrentCulture = culture;
                    CultureInfo.CurrentUICulture = culture;
                }

                // Call the next delegate/middleware in the pipeline
                await next();
            });

            app.Run(async (context) =>
            {
                await context.Response.WriteAsync(
                    $"Hello {CultureInfo.CurrentCulture.DisplayName}");
            });

        }
    }
    ```
    The following code moves the middleware delegate to a class:
    ```
    using Microsoft.AspNetCore.Http;
    using System.Globalization;
    using System.Threading.Tasks;

    namespace Culture
    {
        public class RequestCultureMiddleware
        {
            private readonly RequestDelegate _next;

            public RequestCultureMiddleware(RequestDelegate next)
            {
                _next = next;
            }

            public async Task InvokeAsync(HttpContext context)
            {
                var cultureQuery = context.Request.Query["culture"];
                if (!string.IsNullOrWhiteSpace(cultureQuery))
                {
                    var culture = new CultureInfo(cultureQuery);

                    CultureInfo.CurrentCulture = culture;
                    CultureInfo.CurrentUICulture = culture;

                }

                // Call the next delegate/middleware in the pipeline
                await _next(context);
            }
        }
    }
    ```
    The middleware class must include:

    - A public constructor with a parameter of type `RequestDelegate`.
    - A public method named `Invoke` or `InvokeAsync`. This method must:
        - Return a `Task`.
        - Accept a first parameter of type `HttpContext`.  
    Additional parameters for the constructor and `Invoke`/`InvokeAsync` are populated by dependency injection (DI).

    We can now use `app.UseMiddleware<RequestCultureMiddleware>();` to provide a proper name (as per Microsoft standards) for our custom middleware.
    ```
    using Microsoft.AspNetCore.Builder;

    namespace Culture
    {
        public static class RequestCultureMiddlewareExtensions
        {
            public static IApplicationBuilder UseRequestCulture(
                this IApplicationBuilder builder)
            {
                return builder.UseMiddleware<RequestCultureMiddleware>();
            }
        }
    }
    ```
    The following code calls the middleware from Startup.Configure:
    ```
    public class Startup
    {
        public void Configure(IApplicationBuilder app)
        {
            app.UseRequestCulture();

            app.Run(async (context) =>
            {
                await context.Response.WriteAsync(
                    $"Hello {CultureInfo.CurrentCulture.DisplayName}");
            });
        }
    }
    ```

    Convention-based middleware is constructed once per application lifetime. Because middleware is constructed at app startup, not per-request, _scoped_ lifetime services used by middleware constructors aren't shared with other dependency-injected types during each request. If you must share a _scoped_ service between your middleware and other types, add these services to the `InvokeAsync` method's signature. The `InvokeAsync` method can accept additional parameters that are populated by DI:
    ```
    public class CustomMiddleware
    {
        private readonly RequestDelegate _next;

        public CustomMiddleware(RequestDelegate next)
        {
            _next = next;
        }

        // IMyScopedService is injected into InvokeAsync
        public async Task InvokeAsync(HttpContext httpContext, IMyScopedService svc)
        {
            svc.MyProperty = 1000;
            await _next(httpContext);
        }
    }
    ```
</details>

- <details>
    <summary><h2>Factory-based middleware activation</h2></summary>

    `IMiddlewareFactory`/`IMiddleware` is an extensibility point for middleware activation.

    `UseMiddleware` extension methods check if a middleware's registered type implements `IMiddleware`. If it does, the `IMiddlewareFactory` instance registered in the container is used to resolve the `IMiddleware` implementation instead of using the convention-based middleware activation logic. The middleware is registered as a _scoped_ or _transient_ service in the app's service container.

    Benefits:
    - Activation per client request (injection of scoped services)
    - Strong typing of middleware

    IMiddleware is activated per client request (connection), so scoped services can be injected into the middleware's constructor.

    ### IMiddleware
    [IMiddleware](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.imiddleware) defines middleware for the app's request pipeline. The [InvokeAsync(HttpContext, RequestDelegate)](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.imiddleware.invokeasync) method handles requests and returns a [Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task) that represents the execution of the middleware.

    Middleware activated by convention:
    ```
    public class ConventionalMiddleware
    {
        private readonly RequestDelegate _next;

        public ConventionalMiddleware(RequestDelegate next)
            => _next = next;

        public async Task InvokeAsync(HttpContext context, SampleDbContext dbContext)
        {
            var keyValue = context.Request.Query["key"];

            if (!string.IsNullOrWhiteSpace(keyValue))
            {
                dbContext.Requests.Add(new Request("Conventional", keyValue));

                await dbContext.SaveChangesAsync();
            }

            await _next(context);
        }
    }
    ```

    Middleware activated by MiddlewareFactory:
    ```
    public class FactoryActivatedMiddleware : IMiddleware
    {
        private readonly SampleDbContext _dbContext;

        public FactoryActivatedMiddleware(SampleDbContext dbContext)
            => _dbContext = dbContext;

        public async Task InvokeAsync(HttpContext context, RequestDelegate next)
        {
            var keyValue = context.Request.Query["key"];

            if (!string.IsNullOrWhiteSpace(keyValue))
            {
                _dbContext.Requests.Add(new Request("Factory", keyValue));

                await _dbContext.SaveChangesAsync();
            }

            await next(context);
        }
    }
    ```

    Extensions are created for the middleware:
    ```
    public static class MiddlewareExtensions
    {
        public static IApplicationBuilder UseConventionalMiddleware(
            this IApplicationBuilder app)
            => app.UseMiddleware<ConventionalMiddleware>();

        public static IApplicationBuilder UseFactoryActivatedMiddleware(
            this IApplicationBuilder app)
            => app.UseMiddleware<FactoryActivatedMiddleware>();
    }
    ```

    It isn't possible to pass objects to the factory-activated middleware with [UseMiddleware](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.usemiddlewareextensions.usemiddleware):
    ```
    public static IApplicationBuilder UseFactoryActivatedMiddleware(
        this IApplicationBuilder app, bool option)
    {
        // Passing 'option' as an argument throws a NotSupportedException at runtime.
        return app.UseMiddleware<FactoryActivatedMiddleware>(option);
    }
    ```

    The factory-activated middleware is added to the built-in container in `Program.cs`:
    ```
    var builder = WebApplication.CreateBuilder(args);

    builder.Services.AddDbContext<SampleDbContext>
        (options => options.UseInMemoryDatabase("SampleDb"));

    builder.Services.AddTransient<FactoryActivatedMiddleware>();
    ```

    Both middleware are registered in the request processing pipeline, also in `Program.cs`:
    ```
    var app = builder.Build();

    app.UseConventionalMiddleware();
    app.UseFactoryActivatedMiddleware();
    ```
</details>

<details>
    <summary><h1>References</h1></summary>

In case you need a detailed version, go through the first 3 references thoroughly, I doubt you will need anything else.
- [ASP.NET Core Middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index)
- [Write custom ASP.NET Core middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/write?view=aspnetcore-3.1)
- [Factory-based middleware activation in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/extensibility?view=aspnetcore-3.1)
- [How is the ASP.NET Core Middleware Pipeline built?](https://www.stevejgordon.co.uk/how-is-the-asp-net-core-middleware-pipeline-built)
- [Middleware in ASP.NET Core Web API](https://dotnettutorials.net/lesson/middleware-in-asp-net-core-web-api/)
- [Middleware and Request Pipeline in ASP.NET Core](https://www.tektutorialshub.com/asp-net-core/asp-net-core-middleware-request-pipeline/#:~:text=The%20Request%20Pipeline%20is%20the,through%20the%20pipeline%20and%20back)
</details>