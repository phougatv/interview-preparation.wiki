<details>
  <summary><h2>IEquatable</h2></summary>

### Definition
`IEquatable<T>` is an interface for a class of type `T`, so that it can compare itself to another of the same type. This interface is supposed to be implemented only by `T` itself, so that one instance of `T` has internal knowledge of how to compare its equality to another instance of `T`.

If you implement `IEquatable<T>`, you should also implement `IComparable<T>` if instances of your type can be ordered or sorted. If your type implements `IComparable<T>`, you almost always also implement `IEquatable<T>`.

NOTE: For a value type, you should always implement `IEquatable<T>` and override `Equals(Object)` for better performance. `Equals(Object)` boxes value types and relies on reflection to compare two values for equality. Both your implementation of `Equals(T)` and your override of `Equals(Object)` should return consistent results.

### Example
```
public void Person : IEquatable<Person>
{
    public Boolean Equal(Person person)
    {
        if (ReferencesEqual(this, person)
            return true;
        if (person is null)
            return false;

    }
}
```

### Return Type
Is `Boolean`, true representing that the 2 instances compared, are equal. False otherwise.
### When to use it?
- If there is only one way of testing 2 instances of `T` for equality, or if one of several methods is preferred, then `IEquatable<T>` is the right choice.

</details>

***
<details>
  <summary><h2>IEqualityComparer</h2></summary>

### Definition
### Example
### Return Type
### When to use it?
</details>

***
<details>
  <summary><h2>References</h2></summary>

</details>

***