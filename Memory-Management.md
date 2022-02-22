## 1. What is Managed Code?
The code written in one of the high-level languages (that can be run on top of .NET such as C#, F# and others) which upon compilation generates the [IL](https://docs.microsoft.com/en-us/dotnet/standard/managed-code#intermediate-language--execution) whose execution is managed and supervised by a runtime (in this case CLR, regardless of the implementation for e.g. **Mono, .NET Framework, .NET Core/.NET 5+**) is called managed code.  

## 2. What is Unmanaged Code?
Code that runs outside the context of CLR is called unmanaged code.  

## 3. What is IL & how it is executed?
It is a product of compilation of managed code. This IL is independent from any specific language that run on top of the CLR.  

When we try to run the already compiled program, this is where CLR takes over and starts the process of **Just-In-Time** compiling, or **JIT-ing** your code from **IL** to **machine code** that can actually be run on a CPU. In this way, the CLR knows exactly what your code is doing and can effectively manage it.  

## 4. What is unmanaged code interoperability?
Any code that runs outside the context of CLR is known as unmanaged code. CLR allows passing the boundaries between managed and unmanaged world, this is called **interoperability** or just **interop**.

However, it is important to note that once you do this, when the code passes the boundaries of the runtime, the actual management of the execution is again in the hand of unmanaged code.

## 5. What is automatic memory management (AMM)? Mention a few of its advantages.
It is a service provided by CLR's GC during the [Managed Execution](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process) where GC manages the allocation and release of memory for an application.  

Its advantages -
- Frees developers from having to manually release memory.
- Allocates objects on the managed heap efficiently.
- Reclaims objects that are no longer being used, clears their memory, and keeps the memory available for future allocations. Managed objects automatically get clean content to start with, so their constructors don't have to initialize every data field.
- Provides memory safety by making sure that an object cannot use for itself the memory allocated for another object.

## 7. What is Managed Heap / Virtual Address Space?
When a new process is initialized, the CLR reserves a contiguous region of address space for this process, this reserved address space is called the managed heap.  
Fundamentals of memory-
- By default, on 32-bit computers, each process has a 2-GB user-mode managed heap.
- As an application developer, you work only with managed heap and never manipulate physical memory directly.
- GC allocates and frees virtual memory for you on the managed heap.
- Virtual memory can be in 3 states-
    - **Free -** _Block of memory has no references to it and is available for allocation._
    - **Reserved -** _Block of memory is available for your use and cannot be used for any other allocation request. However, you cannot store data to this memory block until it is committed._
    - **Committed -** _Block of memory is assigned to physical storage._
- Managed heap can get fragmented, meaning that there are free blocks, also known as holes, in the managed heap. When a virtual memory allocation is requested, the GC has to find a single free block that is large enough to satisfy that allocation request. Even if you have 2 GB of free space, an allocation that requires 2 GB will be unsuccessful unless all of that free space is in a single address block.

## 8. How memory allocation works?
When a new process is initialized, the runtime creates a managed heap (defined in the previous question). This managed heap maintains a pointer to the address where the next object in the heap will be allocated. Initially, this pointer is set to the managed heap's base address. All reference types are allocated on the managed heap.  

When an application creates the first reference type, memory is allocated for the type at the base address of the managed heap. When the application creates next object, the GC allocates memory for it in the address space immediately following the first object. As long as the space is available on the managed heap, the GC continues to allocate memory for new objects in this manner.  

To improve performance, the runtime allocates memory for large objects in a separate heap called the **LOH** (**Large Object Heap**).  

## 9. Which is faster, managed heap memory allocation or unmanaged memory allocation and why?
Managed Heap memory allocation is faster then the unmanaged memory allocation, because the CLR allocates memory for an object by adding a value to a pointer, it is almost as fast as allocating memory from the stack. In addition, because new objects that are allocated consecutively are stored contiguously in the managed heap, an application can access the objects very quickly.

## 10. What is an application's root and what does it contains?
An application's root is a storage location maintained by **Just-in-time (JIT)** compiler and **CLR**. It either containing null or a reference to an object on the managed heap of the application. If it contains a reference than that reference can fall into any of the following categories -
- References to global objects (though these are not allowed in C#, CIL code does permit allocation of global objects)
- References to any static objects/static fields
- References to local objects within an application's code base
- References to object parameters passed into a method
- References to objects waiting to be finalized
- References to parameters on a thread's stack
- References to CPU registers

## 11. How does the GC determines which objects are not needed while releasing memory?
By examining the application's active roots (explained in previous question). Every application has a set of roots maintained by **CLR**, each root either refers to an object on the managed heap or is set to null. The GC asks the CLR for the list of these roots, using this list, GC creates a graph that contains all the objects that are reachable from the roots.  
Objects that are not in the graph are not reachable from the application's roots, are called **unreachable objects**.

## 12. How does GC performs garbage collection?
- The process of releasing memory is called garbage collection.
- GC upon determining the reachable objects considers unreachable objects garbage and releases memory allocated for them.
- During the collection, the GC examines the managed heap, looking for the blocks of address space occupied by unreachable objects. As it discovers each unreachable object, it uses a memory-copying function to compact the reachable objects in memory, freeing up the blocks of managed heap allocated to unreachable objects.
- Upon successful memory compaction, the GC makes the necessary pointer corrections so that the application's roots point to the object in their new locations. It also positions the managed heap's pointer after the last reachable object.

## 13. Why does GC performs memory compaction?
### In short →
Because without memory compaction, managed heap can get fragmented. This means that there are free blocks, also known as holes, on the managed heap. When a virtual memory allocation is requested, the GC has to find a single free block that is large enough to satisfy that allocation request. Even if you have 2 GB of free space, an allocation that requires 2 GB will be unsuccessful unless all of that free space is in a single address block.  

### Explanation →
As system continues to run, the memory allocation takes place on managed heap, as the time passes by some objects become unreachable as follows →  
R → Reachable objects (🟦)  
U → Unreachable objects (🔺)  
| U | R | R | U | R | U | R | U | R | R | U | R | U | R |  
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |  
|🔺|🟦|🟦|🔺|🟦|🔺|🟦|🔺|🟦|🟦|🔺|🟦|🔺|🟦|  

If one of the conditions for garbage collection is met and GC performs the collection (but does not perform memory compaction), then the virtual address space (VAS / managed heap) will appear as follows →  
O → Occupied VAS / reachable objects (🟦)  
F → Free VAS  
| F | O | O | F | O | F | O | F | O | O | F | O | F | O |  
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |  
| | 🟦 | 🟦 | | 🟦 | | 🟦 | | 🟦 | 🟦 | | 🟦 | | 🟦 |  

Now if GC tries to allocate 2 units of memory (on managed heap) for a new object, then this action will fail unless
all of that free space is in a single address block; hence memory compaction.  

After GC has performed the compaction it moves the reachable objects to one end of the managed heap, makes the necessary pointer corrections and also positions the managed heap's pointer after the last reachable object.  
O → Occupied VAS / reachable objects (🟦)  
F → Free VAS  
| O | O | O | O | O | O | O | O | F | F | F | F | F | F |  
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |  
| 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | | | | | | |  
                                                        🔺 Managed heap's pointer

## 13. When does garbage collection occurs?
The **GC's optimizing engine** determines the best time to perform a collection based on the allocations made.  
Garbage collection occurs when one of the following condition is true-
- The system has low physical memory - this is detected by the low memory notification from the OS.
- The memory that's used by allocated objects on the managed heap surpasses an acceptable threshold. This threshold is continuously adjusted as the process runs.
- When `GC.Collect` method is called. In almost all cases, you don't have to call this method, because the GC runs continuously. It is primarily used for unique situations and testing.

***

### Unanswered Questions
1. Is IL generated for managed code only?
2. Is code written in the unsafe context managed or unmanaged?