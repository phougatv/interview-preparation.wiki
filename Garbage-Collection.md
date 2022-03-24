## Terminology
<details>
    <summary><b>Click to expand</b></summary>

- Live Objects → Reachable Objects, objects that can be accessed by GC (via application roots).  
- Dead Objects → Unreachable Objects, objects that cannot be accessed by GC (via application roots).  
- Managed Heap → Virtual Address Space  
- LOH → Large Object Heap  
- SOH → Small Object Heap  
</details>

## 1. What is automatic memory management (AMM)? Mention few of its advantages.
<details>
    <summary><b>Answer</b></summary>

It is a service provided by CLR's GC during the [Managed Execution](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process) where GC manages the allocation and release of memory for an application.  

- Advantages →  
    - Frees developers from having to manually release memory.
    - Allocates objects on the managed heap efficiently.
    - Reclaims objects that are no longer being used, clears their memory, and keeps the memory available for future allocations. Managed objects automatically get clean content to start with, so their constructors don't have to initialize every data field.
    - Provides memory safety by making sure that an object cannot use for itself the memory allocated for another object.
</details>

## 2. What is Managed Heap / Virtual Address Space?
When a new process is initialized, the CLR reserves a contiguous region of address space for this process, this reserved address space is called the managed heap.  

### Fundamentals of memory →  
- By default, on 32-bit computers, each process has a 2-GB user-mode managed heap.
- As an application developer, you work only with managed heap and never manipulate physical memory directly.
- GC allocates and frees virtual memory for you on the managed heap.
- Virtual memory can be in 3 states-
    - **Free →** _Block of memory has no references to it and is available for allocation._
    - **Reserved →** _Block of memory is available for your use and cannot be used for any other allocation request. However, you cannot store data to this memory block until it is committed._
    - **Committed →** _Block of memory is assigned to physical storage._

## 3. How memory allocation works?
When a new process is initialized, the runtime creates a [managed heap](https://github.com/phougatv/interview-preparation/wiki/Garbage-Collection#2-what-is-managed-heap--virtual-address-space). This managed heap maintains a pointer to the address where the next object in the heap will be allocated. Initially, this pointer is set to the managed heap's base address. All reference types are allocated on the managed heap.  

When an application creates the first reference type, memory is allocated for the type at the base address of the managed heap. When the application creates next object, the GC allocates memory for it in the address space immediately following the first object. As long as the space is available on the managed heap, the GC continues to allocate memory for new objects in this manner.  

To improve performance, the runtime allocates memory for large objects in a separate heap called the **LOH** ([Large Object Heap](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/large-object-heap)).  

## 4. Which is faster, managed heap memory allocation or unmanaged memory allocation and why?
Managed Heap memory allocation is faster then the unmanaged memory allocation, because the CLR allocates memory for an object by adding a value to a pointer, it is almost as fast as allocating memory from the stack. In addition, because new objects that are allocated consecutively are stored contiguously in the managed heap, an application can access the objects very quickly.

## 5. What is an application's root and what does it contains?
An application's root is a storage location maintained by **Just-in-time (JIT)** compiler and **CLR**. It either containing null or a reference to an object on the managed heap of the application. If it contains a reference than that reference can fall into any of the following categories →  
- References to global objects (though these are not allowed in C#, CIL code does permit allocation of global objects)
- References to Garbage collection handles → Handles that point to managed objects and that can be allocated by user code or by the CLR.
- References to any static objects/static fields
- References to local objects within an application's code base
- References to object parameters passed into a method
- References to objects waiting to be finalized
- References to parameters on a thread's stack
- References to CPU registers

## 6. How does the GC determines which objects are not needed while releasing memory?
By examining the application's active roots (explained in previous question). Every application has a set of roots maintained by **CLR**, each root either refers to an object on the managed heap or is set to null. The GC asks the CLR for the list of these roots, using this list, GC creates a graph that contains all the objects that are reachable from the roots.  
Objects that are not in the graph are not reachable from the application's roots, are called **unreachable objects**.  

## 7. When does garbage collection occurs OR What are the conditions for a garbage collection?
The **GC's optimizing engine** determines the best time to perform a collection based on the allocations made.  
Garbage collection occurs when one of the following condition is true →  
- The system has low physical memory - this is detected by the low memory notification from the OS.
- The memory that's used by allocated objects on the managed heap surpasses an acceptable threshold. This threshold is continuously adjusted as the process runs.
- When `GC.Collect` method is called. In almost all cases, you don't have to call this method, because the GC runs continuously. It is primarily used for unique situations and testing.  

## 8. How does GC performs garbage collection OR What happens during a garbage collection?
The process of releasing memory is called garbage collection.  
- A marking phase that finds and creates a list of all live objects.
- A relocating phase that updates the references to the objects that will be compacted.
- A compacting phase that reclaims the space occupied by the dead objects and compacts the surviving objects. The compacting phase moves objects that have survived a garbage collection toward the older end of the segment.  
Ordinarily, the LOH is not compacted, because copying large objects imposes a performance penalty. However, it can be done on-demand by using by using `GCSettings.LargeObjectHeapCompactionMode` property to compact the LOH.  
In addition LOH is automatically compacted when a hard limit is set by specifying either →  
    - A memory limit on a container.
    - The `GCHeapHardLimit` or `GCHeapHardLimitPercent` runtime configuration options.  
- During the collection, the GC examines the managed heap, looking for the blocks of address space occupied by unreachable objects. As it discovers each unreachable object, it uses a memory-copying function to compact the reachable objects in memory, freeing up the blocks of managed heap allocated to unreachable objects.
- Upon successful memory compaction, the GC makes the necessary pointer corrections so that the application's roots point to the object in their new locations. It also positions the managed heap's pointer after the last reachable object.

## 9. Why does GC performs memory compaction?
### In short →
Because without memory compaction, managed heap can get fragmented. This means that there are free blocks, also known as holes, on the managed heap. When a virtual memory allocation is requested, the GC has to find a single free block that is large enough to satisfy that allocation request. Even if you have 2 GB of free space, an allocation that requires 2 GB will be unsuccessful unless all of that free space is in a single address block.  

### A bit long →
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

## 10. Explain GC generations?
The **GC algorithm** is based on several considerations →
- It is faster to compact the memory for a portion of the managed heap than for the entire managed heap.
- Newer objects have shorter lifetimes and older objects have longer lifetimes.
- Newer objects tend to be related to each other and accessed by the application around the same time.  

Garbage collection primarily occurs with the reclamation of short-lived objects. To optimize the performance of GC, the managed heap is divided into 3 generations, 0, 1, and 2, so it can handle long-lived and short-lived objects separately. The GC stores newly created objects in generation 0. Objects created early in the application's lifetime that survive collections are promoted and stored in generations 1 and 2 respectively. Because it is faster to compact a portion of the managed heap than the entire heap, this scheme allows the GC to release the memory in a specific generation rather than release the memory for the entire managed heap each time it performs a collection.  

- **Generation 0 →**  
This is the youngest generation and contains short-lived objects. An example of a short-lived object is a temporary variable. Garbage collection occurs most frequently in this generation.  
Newly allocated objects form a new generation of objects and are implicitly generation 0 collections. Most objects are reclaimed for garbage collection in generation 0 and don't survive to the next generation.  
If an application attempts to create a new object when generation 0 is full, the GC performs a collection in an attempt to free address space for the object. The garbage collector starts by examining the objects in generation 0 rather than all objects in the managed heap. A collection of generation 0 alone often reclaims enough memory to enable the application to continue creating new objects.  

- **Generation 1 →**  
This contains short-lived objects and serves as a buffer between short-lived objects and long-lived objects.  
After GC performs a collection of generation 0, it compacts the memory for the reachable objects and promotes them to generation 1. Because objects that survive collections tend to have longer lifetimes, it makes sense to promote them to a higher generation. The GC doesn't have to reexamine the objects in generations 1 and 2 each time it performs a collection of generation 0.  
If a collection of generation 0 does not reclaim enough memory for the application to create a new object, the GC can perform a collection of generation 1, then generation 2. Objects in generation 1 that survive collections are promoted to generation 2.

- **Generation 2 →**  
This contains long-lived objects. An example of a long-lived object is a static data that is live for the duration of the process.  
Objects in generation 2 that survive a collection remain in generation 2 until they are determined to be unreachable in a future collection.  

If newly created objects are large objects (have a size greater than or equal to 85,000 bytes), then they go on the LOH, which also referred as the _Generation 3_. Generation 3 is a physical generation that's logically collected as part of generation 2.  

Garbage collections occur on specific generations as conditions warrant. **Collecting a generation means collecting objects in that generation and all its younger generations**. A generation 2 collection is also know as a **Full Garbage Collection**, because it reclaims objects in all generations (that is, all objects in the managed heap).

## 11. Explain survival and promotions?  
Objects that are not reclaimed in a garbage collection are known as **survivors** and are promoted to the next generation →
- Objects that survive a generation 0 garbage collection are promoted to generation 1.
- Objects that survive a generation 1 garbage collection are promoted to generation 2.
- Objects that survive a generation 2 garbage collection remain in generation 2.  

When the garbage collector detects that the survival rate is high in a generation, it increases the threshold of allocations for that generation. The next collection gets a substantial size of reclaimed memory.  

The CLR continually balances two priorities →
- Not letting an application's working set get too large by delaying garbage collection.
- Not letting the garbage collection run too frequently.  

## 12. What is large object, small object, large object heap and small object heap?
The .NET GC divides objects up into small and large objects. When object is large some attributes with it become more significant that if the object is small. For instance, compacting it (meaning copying the memory elsewhere on the heap), is expensive.  

A managed heap is a chunk of memory that the GC reserves from the OS (via calling `VirtualAlloc`) on behalf of managed code. When the CLR gets loaded 2 initial heap segments gets allocated → _one for small objects_ and _one for large objects_ which will be referred to as SOH (small object heap) and LOH (large object heap) respectively.  

The allocation request are then fulfilled by allocating memory to the managed object on the managed heap segment. If the requested size by an object is < 85,000 bytes it will be placed on SOH segment; otherwise it will be placed on LOH segment.

- **Large object →**  
When an object has a size >= 85,000 bytes or more it is considered as large object.  

- **Small object →**
When an object has a size < 85,000 bytes it is considered as small object.  

- **Large Object Heap →**  
An object is placed on the LOH if it is a large object. During garbage collection on LOH, the compaction is expensive, so GC choose to sweep them, meaning making a free list out of dead objects that can be re-used later to fulfill large object allocation request. Adjacent dead objects are made into 1 free object.  
An important thing to keep in mind is that even though today GC don’t compact LOH, but it might in future. So if you allocate large objects and want to make sure that they don’t move you should still pin them

- **Small Object Heap →**  
An object is placed on the SOH if it is a small object. The generation collection by GC is performed on SOH. The user code can only allocate on SOH in generation 0 or on LOH (for large objects).  
Only GC can allocate objects in generation 1 (by promoting survivors from generation 0) and generation 2 (by promoting survivors from generation 1 and 2).
