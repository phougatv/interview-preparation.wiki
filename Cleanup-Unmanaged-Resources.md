## What are different type of resource deallocation?
The are 2 types of resource deallocation→
- Deterministic Resource Deallocation
- Indeterministic Resource Deallocation

## What is deterministic resource deallocation?
The resource is marked for deallocation by implementing `IDisposable` on the class and informing GC not to run the finalizer of this object (`GC.SuppressFinalize(this)`). In it's next run GC will collect the memory of the resource. This process of resource deallocation is called deterministic because the dev knows the point in time when the deallocation will occur.

## What is indeterministic resource deallocation?

##