<details>
    <summary>🔹<b>HTTP Request Pipeline</b></summary>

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
    <summary>🔹<b>Middleware</b></summary>
ASP.NET Core request handling is achieved by chaining one or more `RequestDelegate` instances together. At a higher level, we often see this as a sequence of middleware components. When defining a middleware class, one of the main requirements is that it include a method named either `Invoke` or `InvokeAsync`.
Middleware is a software component that's assembled into the app's HTTP Request Pipeline to handle requests and responses. Each component →  
- Chooses whether to pass the request to the next component in the pipeline.
- Can perform action
</details>