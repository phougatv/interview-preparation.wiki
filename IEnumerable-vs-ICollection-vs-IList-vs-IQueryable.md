<details>
    <summary><h2>IEnumerable{T}</h2></summary>

Exposes the enumerator, which supports a simple iteration over a collection of a specified type. For more details visit [`IEnumerable<T>`](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/ienumerable.cs) provided source code:
```
public interface IEnumerable<out T> : IEnumerable
{
    // Returns an IEnumerator for this enumerable Object.  The enumerator provides
    // a simple way to access all the contents of a collection.
    /// <include file='doc\IEnumerable.uex' path='docs/doc[@for="IEnumerable.GetEnumerator"]/*' />
    new IEnumerator<T> GetEnumerator();
}
```
`IEnumerable` in the above code-snippet is the base interface for all non-generic collections that can be enumerated.  It contains a single method, `GetEnumerator`, which returns `IEnumerator`.

`IEnumerator` is a base interface for all enumerators, providing a simple approach to iterating over a collection by exposing:
- Property `Current` → Returns the current element of the enumeration.
- Method `MoveNext` → Advances the enumerator to the next element of the enumeration and returns a `Boolean` indicating whether an element is available.
- Method `Reset` → Resets the enumerator to the beginning of the enumeration, starting over.

To remain compatible with methods that iterate non-generic collections, `IEnumerable<T>` implements `IEnumerable`. This allows a `IEnumerable<T>` collection to be passed to a method that expects an `IEnumerable` object.

> `IEnumerable<T>` is a generic equivalent of `IEnumerable`.

When querying data and returning `IEnumerable<T>`, the execution will be LINQ-to-object, means all objects matching the original query will be loaded into memory from database. If any filters exist in the query, they will be applied on the objects once they have been loaded into memory.
```
// using IEnumerable
IEnumerable<Book> query = _db.Book.Where(a => a.Title.StartsWith("T"));
query = query.Take(2); // 500 records returned, 2 records filtered

// SQL statement generated
/**
SELECT [b].[Id], [b].[Author], [b].[ISBN], [b].[Title]
FROM [Book] AS [b]
WHERE [b].[Title] LIKE N'T%'
*/
```
In the above example, the SQL statement executed at database layer returns all records that match the WHERE criteria, even though we are looking for first two records. Take(2) filter is applied only after the results have been loaded into the application's memory.

### Properties
- It provides only one method `IEnumerator<T> GetEnumerator();`.
- The enumerator performs a simple iteration over a collection of a specified type.
- The collection it provides is `readonly`.
- `IEnumerable<T>` allows for lazy-loading.
- Only works with `foreach` loop.

### What it cannot do?
- Since it is `readonly`, thus modification cannot be performed on it. Any modification attempt will require you to store the collection in a new variable of type `List<T>`.
- You cannot `Add` or `Remove` items from the collection, since this is a modification attempt.
- To know the `Count` you are required to iterate over the entire collection, so it will take O(n) time to calculate the number of elements in the collection.

### Use it when
- You need to iterate over the elements in a collection.
- You need to perform read-only operation on the collection.
</details>

***
<details>
    <summary><h2>ICollection{T}</h2></summary>

Defines methods to manipulate generic collection. Checkout [ICollection<T>](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/icollection.cs) source code.

### Properties
- Gets the number of items in the collection using `Count` in O(1) time.
- `Add` or `Remove` a specified `item` from it.
- Can check if it `Contains` a specified `item`.

### What it cannot do?
- Sort the collection. If we try to sort it, a new collection will be created during the process.
- Access or modify a specific item using the index.

### Use it when
- You need the count of the collection.
- You need to add or remove specified item to the collection.
- You need to check if a specified item exists in the collection.
</details>

***
<details>
    <summary><h2>IList{T}</h2></summary>

Represents a strongly typed list of objects that can be accessed by index. Provides methods to search, sort, and manipulate lists. Checkout [`IList<T>`](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/ilist.cs) and its implementation [`List<T>`](https://github.com/microsoft/referencesource/blob/master/mscorlib/system/collections/generic/list.cs)

### Properties
- Everything `ICollection<T>` can do.
- Sort the collection.
- Access the collection using index.
- Gets the index of a particular item, if it is in the list, -1 if it is not in the list.
- Removes the item at a specified index using `RemoveAt`.

### Use it when
- You want complete control over the collection in terms of modification, sorting, accessing elements using index etc.
</details>

***

<details>
  <summary><h2>IQueryable{T}</h2></summary>

Provides functionality to evaluate queries against a specific data source wherein the type of the data is known. Checkout [`IQueryable<T>`](https://github.com/microsoft/referencesource/blob/master/System.Core/System/Linq/IQueryable.cs) source code.

It inherits the `IEnumerable<T>` interface so that if it represents a query, the results of that query can be enumerated. When using LINQ, `IQueryable<T>` converts LINQ expression to SQL statement which is executed on database layer.
```
// Using IQueryable
IQueryable<Book> query = _db.Book.Where(a => a.Title.StartsWith("T")); 
query = query.Take(2); // 2 records returned, 2 records filtered

// SQL statement generated
/**
SELECT TOP(@__p_0) [b].[Id], [b].[Author], [b].[ISBN], [b].[Title]
FROM [Book] AS [b]
WHERE [b].[Title] LIKE N'T%'
*/
```
`IQueryable<T>` returns records filtered at database layer. This improves performance of the query and memory used.

### Use it when
- [You need to query remote database.](https://stackoverflow.com/questions/1578778/using-iqueryable-with-linq#answer-1578977)
</details>

***
<details>
  <summary><h2>References</h2></summary>

- [IEnumerable{T} Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)
- [ICollection{T} Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?redirectedfrom=MSDN&view=net-6.0)
- [IList{T} Interface](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?redirectedfrom=MSDN&view=net-6.0)
- [IQueryable{T}](https://docs.microsoft.com/en-us/dotnet/api/system.linq.iqueryable-1?view=net-6.0)
- [Understanding IEnumerable, ICollection, IList and IQueryable interfaces in C#](https://victorakpan.com/blog/understanding-ienumerable-icollection-ilist-iqueryable-interfaces)
- [When To Use IEnumerable, ICollection, IList And List](https://www.claudiobernasconi.ch/2013/07/22/when-to-use-ienumerable-icollection-ilist-and-list/)
- [IEnumerable<T>,IQueryable<T>, ICollection<T> & IList<T>: What is the difference and Where to use what](https://codingcanvas.com/ienumerabletiqueryabletilistt-icollectiont-what-is-the-difference-and-where-to-use-what/)
- [Why use ICollection and not IEnumerable or List<T> on many-many/one-many relationships?](https://stackoverflow.com/questions/10113244/why-use-icollection-and-not-ienumerable-or-listt-on-many-many-one-many-relatio#answer-10113331)
- [IEnumerable vs ICollection vs IList vs IQueryable in C#](https://medium.com/developers-arena/ienumerable-vs-icollection-vs-ilist-vs-iqueryable-in-c-2101351453db)
</details>

***