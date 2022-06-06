## What is "GetHashCode()"?
This is a method on `Object`, calling this will return a hash (an integer value) that represents your object in a hash-table.

## What is "GetHashCode()" used for?
- ✔️ It is by design useful for only one thing → putting an object in a hash table. Hence the name.
- ❌ Do not use it for anything else. Using it for anything else might result in unexpected behavior, even security breaches.

## Why do we have this method on "Object" in the first place?
When the CLR type system was designed there were no generic-types and therefore a general-purpose hash-table needed to be able to store any object.

## Override Object.GetHashCode() in your custom type
Your custom class: `Person`.

- When your custom type contains only non-collection types
    ```
    public class Person
    {
        public String Name { get; private set; }
        public DateTime Dob { get; private set; }
    
        public override Int32 GetHashCode()
        {
            return HashCode.Combine(Name, Dob);
        }
    }
    ```
- When you custom type contains a collection type

## Do's
- ✔️ The implementation of `GetHashCode` must be extremely fast; the whole point of `GetHashCode` is to optimize lookup operation; if the call to `GetHashCode` is slower than looking through those ten thousand items one at a time, then you haven't made any performance gains.
- ✔️ The distribution of hash codes must be random, meaning that if there are commonalities in the objects being hashed, there should not be similar commonalities in the hash codes produced. If clustered data produces clustered hash values then that might decrease the number of buckets used and cause a performance problem when the bucket gets really big.
- ✔️ 2 identical strings can have different hash codes in different versions of the CLR, and in fact they do.

## Dont's
- ❌ Don’t store string hashes in databases and expect them to be the same forever, because they won’t be.
- ❌ It’s not legal or smart to make an implementation of GetHashCode that goes into an infinite loop

The integer returned by GetHashCode must never change while the object is contained in a data-structure that depends on the hash code remaining stable

<details>
  <summary><h1>References</h1></summary>

- [Guidelines and rules for GetHashCode](https://ericlippert.com/2011/02/28/guidelines-and-rules-for-gethashcode/)
- [Why is String.GetHashCode() different each time I run my program in .NET Core?](https://andrewlock.net/why-is-string-gethashcode-different-each-time-i-run-my-program-in-net-core/)
- [HashCode Struct](https://docs.microsoft.com/en-us/dotnet/api/system.hashcode?view=netcore-2.1)
</details>