## 1. Managed Code

### Unanswered Questions
1. Is IL generated for managed code only?
2. Is code written in the unsafe context managed or unmanaged?

### 1. What is Managed Code?
The code written in one of the high-level languages (that can be run on top of .NET such as C#, F# and others) which upon compilation generates the [IL](https://docs.microsoft.com/en-us/dotnet/standard/managed-code#intermediate-language--execution) whose execution is managed and supervised by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.  

### 2. What is Unmanaged Code?
Code that runs outside the context of CLR is called unmanaged code.  

### 3. What is IL & how it is executed?
It is a product of compilation of managed code. This IL is independent from any specific language that run on top of the CLR.  

When we try to run the already compiled program, this is where CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from **IL** to **machine code** that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.  

### 4. What is unmanaged code interoperability?
Any code that runs outside the context of CLR is known as unmanaged code. CLR allows passing the boundaries between managed and unmanaged world, this is called **interoperability** or just **interop**.

However, it is important to note that once you do this, when the code passes the boundaries of the runtime, the actual management of the execution is again in the hand of unmanaged code.

***

## 2. Automatic Memory Management

### 1. What is automatic memory management (AMM)?
It is a service provided by CLR during the [Managed Execution](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process) where CLR's GC manages the allocation and release of memory for an application.  

### 2. What are the advantages or why do we need automatic memory management?
* Developers don't have to write code to perform memory management tasks, saving a lot of time.
* Elimination of common problems -
     - Error prone custom memory management code
     - Forgetting to free an object and causing a memory leak
     - Attempting to access an object that has already been freed

### 3. What is Managed Heap?
When a new process is initialized, the CLR reserves a contiguous region of address space for this process, this reserved address space is called the managed heap.

### 4. How memory allocation works?
The managed heap (defined in the previous question) maintains a pointer to the address where the next object in the heap will be allocated. Initially, this pointer is set to the managed heap's base address. All reference types are allocated on the managed heap.  

When an application creates the first reference type, memory is allocated for the type at the base address of the managed heap. When the application creates next object, the GC allocates memory for it in the address space immediately following the first object. As long as the space is available on the managed heap, the GC continues to allocate memory for new objects in this manner.  

### 5. Which is faster, managed heap memory allocation or unmanaged memory allocation and why?
Managed Heap memory allocation is faster then the unmanaged memory allocation, because the CLR allocates memory for an object by adding a value to a pointer, it is almost as fast as allocating memory from the stack.  

In addition, because new objects that are allocated consecutively are stored contiguously in the managed heap, an application can access the objects very quickly.

### 6. What is an application's root and what does it contains?
An application's root is a storage location maintained by **Just-in-time (JIT)** compiler and **CLR**. It either containing null or a reference to an object on the managed heap of the application. If it contains a reference than that reference can fall into any of the following categories -
- References to global objects (though these are not allowed in C#, CIL code does permit allocation of global objects)
- References to any static objects/static fields
- References to local objects within an application's code base
- References to object parameters passed into a method
- References to objects waiting to be finalized
- References to parameters on a thread's stack
- References to CPU registers

### 7. Who determines when to perform garbage collection?
The **GC's optimizing engine** determines the best time to perform a collection based on the allocations made.

### 8. How does the GC determines which objects are not needed while releasing memory?
GC determines which objects are no longer being used by examining the application's roots. Every application has a set of roots, each root either refers to an object on the managed heap or is set to null. 

***

## 3. Cleanup Unmanaged Resources

***

## 4. Garbage Collection

***
