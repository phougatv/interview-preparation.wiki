## What is automatic memory management?
Automatic memory management is one of the services that the CLR provides during [Managed Execution](https://docs.microsoft.com/en-us/dotnet/standard/managed-execution-process). The CLR's GC manages the allocation and release of memory for an application. Automatic memory management can eliminate common problems, such as forgetting to free an object and causing a memory leak, or attempting to access memory for an object that has already been freed. This section describes how the garbage collector allocates and releases memory.

## What is managed heap?
When you initialize a new process, the CLR reserves a contiguous region of address space for the process. This reserved address space is called the managed heap.

## How memory is allocated?
When you initialize a new process, the CLR reserves a contiguous region of address space for the process. This reserved address space is called the managed heap. The managed heap maintains a pointer to the address where the next object in the heap will be allocated. Initially, this pointer is set to the managed heap's base address.  

All [reference types](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types) are allocated on the managed heap. When an application creates the first reference type, memory is allocated for the type at the base address of the managed heap. When the application creates the next object, the garbage collector allocates memory for it in the address space immediately following the first object.  

As long as address space is available, the garbage collector continues to allocate space for new objects in this manner. Allocating memory from the managed heap is faster than unmanaged memory allocation. Because the runtime allocates memory for an object by adding a value to a pointer, it is almost as fast as allocating memory from the stack. In addition, because new objects that are allocated consecutively are stored contiguously in the managed heap, an application can access the objects very quickly.

## How memory is released?


## Explain GC generations and performance?

## Try answering the following questions after thoroughly reading this page ->
1. What are the advantages of automatic memory allocation?
2. What is managed heap?

