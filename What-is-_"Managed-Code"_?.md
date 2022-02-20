# What is "Managed Code"?
Code whose execution is managed by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.<br/>
Managed code is written in one of the high-level languages that can be run on top of .NET such as C#, F# and others.
<br/>
<br/>
CLR is in charge of taking the managed code, compiling it into machine code then executing it. On top of that, it provides important services such as, **automatic memory management**, **security boundaries**, and **type safety** just to name a few.
<br/>
<br/>
When you compile code written in those languages with their respective compiler, you don't get machine code. You get **Intermediate Language** code which the runtime then compiles and executes.

# Intermediate Language & execution

# Unmanaged code interoperability