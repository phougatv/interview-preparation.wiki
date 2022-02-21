## 1. Managed Code

### Unanswered Questions
1. Is IL generated for managed code only?
2. Is code written in the unsafe context managed or unmanaged?

### 1. What is Managed Code?
The code written in one of the high-level languages (that can be run on top of .NET such as C#, F# and others) upon compilation generates [IL](https://docs.microsoft.com/en-us/dotnet/standard/managed-code#intermediate-language--execution) whose execution is managed and supervised by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.  

### 2. What is Unmanaged Code?
Code that runs outside the context of CLR is called unmanaged code.  

### 3. What is IL & how it is executed?
It is a product of compilation of managed code. This IL is independent from any specific language that run on top of the CLR.  

When we try to run the already compiled program, this is where CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from **IL** to **machine code** that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.  

### 4. What is unmanaged code interoperability?
Any code that runs outside the context of CLR is known as unmanaged code. CLR allows passing the boundaries between managed and unmanaged world, this is called **interoperability** or just **interop**.

However, it is important to note that once you do this, when the code passes the boundaries of the runtime, the actual management of the execution is again in the hand of unmanaged code.

## 2. Automatic Memory Management

### Unanswered Questions

### 1. What is automatic memory management (AMM)?
It is a service provided by CLR during the [Managed Execution](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process) where CLR's GC manages the allocation and release of memory for an application.  

### 2. What are the advantages or why do we need automatic memory management?
* Developers don't have to write code to perform memory management tasks, saving a lot of time.
* Elimination of common problems -
     - Forgetting to free an object and causing a memory leak
     - Attempting to access an object that has already been freed

### 3. What is managed heap?


## 3. Cleanup Unmanaged Resources

## 4. Garbage Collection