# What is "Managed Code"?
Code whose execution is managed by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.<br/>
Managed code is written in one of the high-level languages that can be run on top of .NET such as C#, F# and others.
<br/>
<br/>
CLR is in charge of taking the managed code, compiling it into machine code then executing it. On top of that, it provides important services such as, **automatic memory management**, **security boundaries**, and **type safety** just to name a few.
<br/>
<br/>
When you compile code written in those languages with their respective compiler, you don't get machine code. You get **Intermediate Language** code which the CLR then compiles and executes.

# Intermediate Language & execution
It is a product of compilation of code written in high-level .NET languages (C#, F# and others). Once you compile your code written in one of these languages, you will get a binary that is made out of IL. It is important to note that the IL is independent from any specific language that runs on top of the CLR.
<br/>
<br/>
Once you produce IL from your high-level code, you will most likely want to run it. This is where the CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from IL to machine code that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.

# Unmanaged code interoperability