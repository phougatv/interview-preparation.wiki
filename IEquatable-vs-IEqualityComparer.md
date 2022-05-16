<details>
  <summary><h2>IEquatable</h2></summary>

### Definition
`IEquatable<T>` is an interface for a `ValueType` or class of type `T`, so that it can compare itself to another object of the same type. This interface is supposed to be implemented only by `T` itself, so that one instance of `T` has internal knowledge of how to compare its equality to another instance of `T`.

If you implement `IEquatable<T>`, you should also override the base class implementations of `Equals(Object)` and `GetHashCode()` so that their behavior is consistent with that of the `Equals(T)` method. If you do override `Equals(Object)`, your overridden implementation is also called in calls to the `static Equals(System.Object, System.Object)` method on your class. In addition, you should overload the `op_Equality` and `op_Inequality` operators. This ensures that all tests for equality return consistent results.

For a value type, you should always implement `IEquatable<T>` and override `Equals(Object)` for better performance. `Equals(Object)` boxes value types and relies on reflection to compare two values for equality. Both your implementation of `Equals(T)` and your override of `Equals(Object)` should return consistent results.

If you implement `IEquatable<T>`, you should also implement `IComparable<T>` if instances of your type can be ordered or sorted. If your type implements `IComparable<T>`, you almost always also implement `IEquatable<T>`.

**NOTE:** _there are some designs where a type supports an order relation, but equality may be distinct from an ordering relation. Consider a_ `Person` _class where you sort alphabetically. Two people with the same name sort the same, but are not the same person._

### Example
An example showing how a class `Engine.cs` implements `IEquatable<T>`:
```
public class Engine : IEquatable<Engine>
{
    #region Public Properties
    /// <summary> Gets the number of Cylinders. </summary>
    public Int32 Cylinders { get; }

    /// <summary> Gets the type of the fuel. </summary>
    public String FuelType { get; }
    #endregion Public Properties

    #region Overriding Equals and GetHashCode Methods
    /// <summary> Compares the instances of engines. </summary>
    /// <param name="obj">The obj.</param>
    /// <returns>True if equal, false otherwise.</returns>
    public override Boolean Equals(Object? obj) => obj is Engine engine && Equals(engine);

    /// <summary> Gets the hash code. </summary>
    /// <returns></returns>
    public override Int32 GetHashCode() => Shared.Utils.HashCode.Of(Cylinders).And(FuelType);        //visit- https://rehansaeed.com/gethashcode-made-easy
    #endregion Overriding Equals and GetHashCode Methods

    #region Overriding IEquatable<Engine>.Equals
    public Boolean Equals([NotNull] Engine engine)
    {
        if (ReferenceEquals(this, engine)
            return true;
        if (engine is null)
            return false;
        engine.Cylinders == Cylinders && engine.FuelType == FuelType;
    }
    #endregion Overriding IEquatable<Engine>.Equals

    #region Operator Overloading
    public static Boolean operator ==(Engine left, Engine right)
    {
        if (ReferenceEquals(left, right))
            return true;
        if (left is null)
            return false;
        if (right is null)
            return false;

        return left.Equals(right);
    }

    public static Boolean operator !=(Engine left, Engine right) => !(left == right);
    #endregion Operator Overloading
}
```

### When to use it?
- If there is only one way of testing 2 instances of `T` for equality, or if one of several methods is preferred, then `IEquatable<T>` is the right choice.
- If you have a custom `value-type`, always implement `IEquatable<T>` to avoid boxing of your type `T` and for better performance.

</details>

***
<details>
  <summary><h2>IEqualityComparer</h2></summary>

### Definition
Defines methods to support the comparison of objects for equality. This interface allows the implementation of customized equality comparison for collections. That is, you can create your own definition of equality for type `T`, and specify that this definition be used with a collection type that accepts the `IEqualityComparer<T>` interface.

A default implementation of this interface is provided by the Default property of the EqualityComparer<T> generic class. The StringComparer class implements IEqualityComparer<T> of type String.

This interface supports only equality comparisons. Customization of comparisons for sorting and ordering is provided by the IComparer<T> generic interface.

### Example
https://khalidabuhakmeh.com/write-and-use-iequalitycomparer

### When to use it?
- When you don't control the code of the type `T` (3rd party library), but you need your own definition of _equality_ for instances of `T`.
- When you want your custom equality comparison different than the existing one.

</details>

***
<details>
  <summary><h2>References</h2></summary>

- [IEquatable{T}](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1?view=net-6.0)
- [IEqualityComparer{T} Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
- [EqualityComparer{T} Class](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.equalitycomparer-1?view=net-6.0)
- [C#: LINQ and IEqualityComparer](http://blog.alex-turok.com/2013/03/c-linq-and-iequalitycomparer.html)
- [Importance of `GetHashCode` definition while implementing IEqualityComparer](http://stackoverflow.com/a/3719802/136967)
- [Differences between IEquatable{T}, IEqualityComparer{T}, and overriding .Equals() when using LINQ on a custom object collection?](https://stackoverflow.com/questions/15797780/differences-between-iequatablet-iequalitycomparert-and-overriding-equals#answer-15798241)
- [Difference between IEqualityComparer{T} and IEquatable{T}? answer 1](https://stackoverflow.com/questions/9316918/what-is-the-difference-between-iequalitycomparert-and-iequatablet#answer-13750292)
- [Difference between IEqualityComparer{T} and IEquatable{T}? accepted answer](https://stackoverflow.com/questions/9316918/what-is-the-difference-between-iequalitycomparert-and-iequatablet#answer-9316941)
- [What's the role of GetHashCode in the IEqualityComparer{T} in .NET?](https://stackoverflow.com/questions/4095395/whats-the-role-of-gethashcode-in-the-iequalitycomparert-in-net)
</details>

***