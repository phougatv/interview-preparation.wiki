<details>
    <summary><h2>IEnumerable{T}</h2></summary>

Exposes the enumerator, which supports a simple iteration over a collection of a specified type. Checkout [its detailed declaration](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/ienumerable.cs) provided by Microsoft:
```
public interface IEnumerable<out T> : IEnumerable
{
    // Returns an IEnumerator for this enumerable Object.  The enumerator provides
    // a simple way to access all the contents of a collection.
    /// <include file='doc\IEnumerable.uex' path='docs/doc[@for="IEnumerable.GetEnumerator"]/*' />
    new IEnumerator<T> GetEnumerator();
}
```

### Properties
- It provides only one method `IEnumerator<T> GetEnumerator();`.
- The enumerator performs a simple iteration over a collection of a specified type.
- The collection it provides is `readonly`.
- Only works with `foreach` loop.

### What it cannot do?
- Since it is `readonly`, thus modification cannot be performed on it. Any modification attempt will require you to store the collection in a new variable of type `List`.
- You cannot `Add` or `Remove` items from the collection, since this is a modification attempt.
- To know the `Count` you are required to iterate over the entire collection, so time-complexity becomes O(n).

### Use it when
- You have to perform only read operation on the items of the collection. If you have to do anything more than this, prefer `ICollection` or `IList`.
</details>

***
<details>
    <summary><h2>ICollection{T}</h2></summary>

Defines methods to manipulate generic collection. Checkout [its detailed declaration](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/icollection.cs) provided by Microsoft:
```
public interface ICollection<T> : IEnumerable<T>
{
    // Number of items in the collections.        
    int Count { get; }

    bool IsReadOnly { get; }

    void Add(T item);

    void Clear();

    bool Contains(T item); 
            
    // CopyTo copies a collection into an Array, starting at a particular
    // index into the array.
    // 
    void CopyTo(T[] array, int arrayIndex);
            
    //void CopyTo(int sourceIndex, T[] destinationArray, int destinationIndex, int count);

    bool Remove(T item);
}
```
### Properties
- Gets the number of items in the collection using `Count` in O(1) time.
- `Add` or `Remove` a specified `item` from it.
- Can check if it `Contains` a specified `item`.

### What it cannot do?
- Sort the collection. If we try to sort it, a new collection will be created during the process.
- Access or modify a specific item using the index.

### Use it when
Your needs to modify the collection are satisfied by the methods defined to manipulate the collection. In case you need more control over modification of the collection use `IList`.
</details>

***
<details>
    <summary><h2>IList{T}</h2></summary>

Represents a strongly typed list of objects that can be accessed by index. Provides methods to search, sort, and manipulate lists. Checkout [IList](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/ilist.cs) and its implementation [List](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/list.cs)

### Properties
- Everything `ICollection<T>` can do.
- Sort the collection.
- Access the collection using index.
- Gets the index of a particular item, if it is in the list, -1 if it is not in the list.
- Removes the item at a specified index using `RemoveAt`.

### Use it when
You want complete control over the collection in terms of modification, sorting, accessing etc.
</details>

***
<details>
  <summary><h2>References</h2></summary>

- [IEnumerable<T> Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)
- [ICollection<T> Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?redirectedfrom=MSDN&view=net-6.0)
- [IList<T> Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?redirectedfrom=MSDN&view=net-6.0)
- [Understanding IEnumerable, ICollection, IList and IQueryable interfaces in C#](https://victorakpan.com/blog/understanding-ienumerable-icollection-ilist-iqueryable-interfaces)
- [When To Use IEnumerable, ICollection, IList And List](https://www.claudiobernasconi.ch/2013/07/22/when-to-use-ienumerable-icollection-ilist-and-list/)
- [IEnumerable<T>,IQueryable<T>, ICollection<T> & IList<T>: What is the difference and Where to use what](https://codingcanvas.com/ienumerabletiqueryabletilistt-icollectiont-what-is-the-difference-and-where-to-use-what/)
- [Why use ICollection and not IEnumerable or List<T> on many-many/one-many relationships?](https://stackoverflow.com/questions/10113244/why-use-icollection-and-not-ienumerable-or-listt-on-many-many-one-many-relatio#answer-10113331)
- [IEnumerable vs ICollection vs IList vs IQueryable in C#](https://medium.com/developers-arena/ienumerable-vs-icollection-vs-ilist-vs-iqueryable-in-c-2101351453db)
</details>

***