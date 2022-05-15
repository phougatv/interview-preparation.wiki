<details>
  <summary><h2>IComparable</h2></summary>

### Definition
This interface is implemented by types whose values can be ordered or sorted. It requires that implementing types define a single method, [`CompareTo(Object)`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable.compareto?view=net-6.0#system-icomparable-compareto(system-object)), that indicates whether the position of the current instance in the sort order is before, after, or the same as a second object of the same type.

### Example
For example, if you have an array of objects of type `Person` (your custom type), and you call `Array.Sort` on that array, `IComparable.CompareTo(Object)` provides the comparison of `persons` during the sort.
```
//Method definition provided by the class that implements IComparable
public class Person : IComparable
{
    public Int32 Age { get; private set; }
    //Other definition of the class.

    Int32 IComparable.CompareTo(Object obj)
    {
        if (this.Age > obj.Age)
            return 1;
        if (this.Age < obj.Age)
            return -1;
        return 0;
    }
}

//How it is used for comparisons by other classes.
public static class Array
{
    public static void Sort(Object[] persons)
    {
        //Other logic

        if (person.CompareTo(people[i]) > 0)
            //do something when person is greater than people[i]
        if (person.CompareTo(people[i] < 0)
            //do something when person is less than people[i]
        else
            //do something when both are equal.

        //remaining logic
    }
}
```

### Return Type
The implementation of the `IComparable.CompareTo(Object)` method must return an `Int32` that has one of 3 values:
| Value | Meaning |
| --- | --- |
| Less than 0 (-1) | The current instance precedes the object specified by the `CompareTo` method in the sort order. |
| 0 | This current instance occurs in the same position in the sort order as the object specified by the `CompareTo` method |
| Greater than 0 (1) | This current instance follows the object specified by the `CompareTo` method. |

### When to use it?
- Your custom type needs to be ordered or sorted.
- Your custom type needs a default sort order.
</details>

***
<details>
  <summary><h2>IComparer</h2></summary>

### Definition
The role of `IComparer` is to provide more comparison mechanisms or even customize the sort order of a type's collection.

### Example
In the following example we compare the `Age` of a `person` in a reverse order.
```
public class Person : IComparable
{
    public Int32 Age { get; private set; }
    //Other definition of the class.

    Int32 IComparable.CompareTo(Object obj)
    {
        if (this.Age > obj.Age)
            return 1;
        if (this.Age < obj.Age)
            return -1;
        return 0;
    }

    public class ReversePersonBasedOnAge : IComparer
    {
        if (this.Age > obj.Age)
            return -1;
        if (this.Age < obj.Age)
            return 1;
        return 0;
    }
}


//Class that uses this ReversePersonBasedOnAge
public static void Main()
{
    var people = new List<Person> { multiple items... };
    Array.Sort(persons, new ReversePersonBasedOnAge())
}
```

### Return Type
The `IComparer.Compare` method requires a tertiary comparison. 1, 0, or -1 is returned depending on whether one value is greater than, equal to, or less than the other.
| Value | Meaning |
| --- | --- |
| Less than 0 (-1) | The current instance precedes the object specified by the `IComparer.Compare` method in the sort order. |
| 0 | This current instance occurs in the same position in the sort order as the object specified by the `IComparer.Compare` method |
| Greater than 0 (1) | This current instance follows the object specified by the `IComparer.Compare` method. |

### When to use it?
- You need more comparison mechanism.
    - You need to sort an array of `Person` based on property: `FirstName` or `LastName` etc.
- You need to customize the sort order.
</details>

***