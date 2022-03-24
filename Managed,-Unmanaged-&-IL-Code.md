## 1. What is Managed Code?
<details>
    <summary><b>Answer</b></summary>

The code written in one of the high-level languages (that can be run on top of .NET such as C#, F# and others) which upon compilation generates the [IL](https://docs.microsoft.com/en-us/dotnet/standard/managed-code#intermediate-language--execution) whose execution is managed and supervised by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.
</details>

## 2. What is Unmanaged Code?
<details>
    <summary><b>Answer</b></summary>

Code that runs outside the context of CLR is called unmanaged code.
</details>

## 3. What is IL & how it is executed?
<details>
    <summary><b>Answer</b></summary>

It is a product of compilation of managed code. This IL is independent from any specific language that run on top of the CLR.

When we try to run the already compiled program, this is where CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from **IL** to **machine code** that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.
</details>

## 4. What is unmanaged code interoperability?
<details>
    <summary><b>Answer</b></summary>

Any code that runs outside the context of CLR is known as unmanaged code. CLR allows passing the boundaries between managed and unmanaged world, this is called **interoperability** or just **interop**.

However, it is important to note that once you do this, when the code passes the boundaries of the runtime, the actual management of the execution is again in the hand of unmanaged code.
</details>