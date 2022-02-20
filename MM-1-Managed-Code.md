## What is "Managed Code"?
Code whose execution is managed and supervised by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.<br/>
Managed code is written in one of the high-level languages that can be run on top of .NET such as C#, F# and others.  

CLR is in charge of taking the managed code, compiling it into machine code then executing it. On top of that, it provides important services such as, **automatic memory management**, **security boundaries**, and **type safety** just to name a few.  

When you compile code written in those languages with their respective compiler, you don't get machine code. You get **Intermediate Language** code which the CLR then compiles and executes.

## What is IL & how it is executed?
It is a product of compilation of code written in high-level .NET languages (C#, F# and others). Once you compile your code written in one of these languages, you will get a binary that is made out of IL. It is important to note that the IL is independent from any specific language that runs on top of the CLR.  

Once you produce IL from your high-level code, you will most likely want to run it. This is where the CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from IL to machine code that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.  

Intermediate Language is sometimes also called Common Intermediate Language (CIL) or Microsoft Intermediate Language (MSIL).

## What is unmanaged code interoperability?
Any code that runs outside the context of CLR is known as **unmanaged code**.
CLR allows passing the boundaries between managed and unmanaged world, this is called **interoperability** or just **interop**.  

However, it is important to note that once you do this, when the code passes the boundaries of the runtime, the actual management of the execution is again in the hand of unmanaged code.  

C# allows the use of unmanaged constructs such as pointers directly in code by utilizing what is know as **unsafe context**  

* [What is difference between unsafe code and unmanaged code in C#?](https://stackoverflow.com/questions/3771042/what-is-difference-between-unsafe-code-and-unmanaged-code-in-c?noredirect=1&lq=1#answer-3771092)
* [Is C# unsafe code managed?](https://stackoverflow.com/questions/37696371/is-c-sharp-unsafe-code-managed)