<details>
    <summary><b><u>HTTP Request Pipeline</u></b></summary>

The _Request Pipeline_ is a mechanism used by ASP.NET Core applications to process the HTTP requests and responses. The individual component that builds the request pipeline are called [_Request Delegates_](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Http.Abstractions/src/RequestDelegate.cs).

RequestDelegate.cs →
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
The RequestDelegate type represents any Task returning method, which has a single parameter of type HttpContext. A RequestDelegate can therefore operate on the HttpContext asynchronously.
</details>

<details>
    <summary><b><u>Middleware</u></b></summary>

ASP.NET Core request handling is achieved by chaining one or more `RequestDelegate` instances together. At a higher level, we often see this as a sequence of middleware components.  
Each middleware component →  
- Chooses whether to pass the request to the next component in the pipeline.
- Can perform action work before and after the next component in the pipeline.

When defining a middleware class, one of the main requirements is that it include a method named either `Invoke` or `InvokeAsync`, the later is more commonly used.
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

            // Call the next request-delegate/middleware-component in the pipeline
            await _next(context);
        }
    }
}
```
</details>