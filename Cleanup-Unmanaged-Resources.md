## What are different type of resource deallocation?
The are 2 types of resource deallocation →
- Deterministic Resource Deallocation
- Indeterministic Resource Deallocation

## What is deterministic resource deallocation?
The resource is marked for deallocation by implementing `IDisposable` pattern on the class and informing GC not to run the finalizer of this object (`GC.SuppressFinalize(this)`). In it's next collection run GC will collect the memory of the resource. This process of resource deallocation is called deterministic resource deallocation because the dev knows the point in time when the deallocation will occur.  

### Use case →
- Any type that owns managed (`IDisposable`) resources.
- Any type that owns unmanaged resources.
- Any type that owns both managed and unmanaged resources.
- Any type that derives from an `IDisposable` class. Deriving from types that own unmanaged resources is not recommended; it is usually a cleaner object-oriented design to have such types as fields rather than base types.

## What is indeterministic resource deallocation?
It means that the resource deallocation occurs at an indeterminate time and destructor/finalizer is responsible for freeing the resources.

### Drawbacks →  
- Indeterministic: Finalizers are executed by the GC on a dedicated thread. The GC decides when to run them. If a reference is kept to the object, it is possible that the finalizer will not be executed until you exit the application.
- Overhead: unless the finalizer is suppressed, the GC has some todo with the objects to destroy.
- Dangerous: if finalizer throws an exception, it is considered fatal and will crash the whole application.
- It becomes much more difficult to write reliable software.
- Finalizer does not work in .NET Core / .NET 5.0+ anymore -
    - [Finalizer does not work in .NET Core](https://stackoverflow.com/questions/44732234/why-does-the-finalize-destructor-example-not-work-in-net-core)
    - [Spec shouldn't promise that finalizers run on application termination](https://github.com/dotnet/csharpstandard/issues/291)
    - [API review: During shutdown, revisit finalization and provide a way to clean up resources](https://github.com/dotnet/runtime/issues/16028)

## How to clean up managed and unmanaged resources by implementing IDisposable?  
By implementing the [Dispose Pattern](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)  
```
public class A : IDisposable
{
    private Boolean _disposed = false;  //A check for GC to know if the object of A is already disposed

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    // This is redundant as per the following - https://github.com/dotnet/runtime/issues/16028.
    ~DisposableClass()
    {
        //To avoid performing the release of managed resources when GC calls this finalizer.
        //If set true will try to release of managed resources, and if those resources have been already release, the app may crash.
        Dispose(false);
    }

    protected virtual void Dispose(bool isCalledFromDispose)
    {
        if (_disposed)
            return;

        if (isCalledFromDispose)
        {
            // free managed objects that implement IDisposable only
        }

        // release any unmanaged objects
        // set the large object references to null

        _disposed = true;
    }
}
```  

## What is the best approach to cleanup managed (that implements `IDisposable`)/unmanaged resources?
The best approach to cleanup managed/unmanaged resources is to follow the deterministic resource cleanup approach.