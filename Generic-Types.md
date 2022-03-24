## 1. What are _Generics_?
<details>
    <summary><b>Answer</b></summary>

Generics are methods, classes, structures, and, interfaces that have placeholders (type parameters) for one or more of the types that they store or use.

Generics let you tailor a method, class, structure, or interface to the precise data type it acts upon. For example, instead of using the `Hashtable` class, which allows key-value pairs to be of any type, you can use the `Dictionary<TKey, TValue>` generic class and specify the types allowed for the key and the value.

Because a generic type definition is only a template, one cannot create instances of a class, structure, or interface that is a generic type definition.
</details>

## 2. Generic terminology.
<details>
    <summary><b>Answer</b></summary>

- **Generic Type Definition** →  
    It is a class, structure, or interface declaration that functions as a template, with placeholders for the types that it can contain 
    or use.  

    For example, the `System.Collections.Generic.Dictionary<TKey,TValue>` class can contain two types: keys and values. Because a generic 
    type definition is only a template, you cannot create instances of a class, structure, or interface that is a generic type definition.

- **Generic Type Parameters** or **Type Parameters** →  
    They are the placeholders in a generic type or method definition. The `System.Collections.Generic.Dictionary<TKey,TValue>` generic 
    type has two type parameters, `TKey` and `TValue`, that represent the types of its keys and values.

- **Constructed Generic Type** or **Constructed Type** →
    It is the result of specifying types for the generic type parameters of a generic type definition.

- **Generic Type Argument** →
    It is any type (`System.String`, `System.Int32`, `System.Int64` etc.) that is substituted for a generic type parameter.

- **Constraints** →
    They are limits placed on generic type parameters. For example, you might limit a type parameter to types that implement the 
    `System.Collections.Generic.IComparer<T>` generic interface, to ensure that instances of the type can be ordered.

    You can also constrain type parameters to types that have a particular base class, that have a parameterless constructor, or that are 
    reference types or value types.

    Users of the generic type cannot substitute type arguments that do not satisfy the constraints.
</details>

## 3. Which of the following 2 code snippets is the _Generic Method Definition_ and why?
<details>
    <summary><b>Code Snippet</b></summary>

- **A**  
    ```
    class GenericClass<T>
    {
        T Method(T arg)
        {
            T temp = arg;
            //...
            return temp;
        }
    }
    ```

- **B**  
    ```
    class SomeClass
    {
        T Method<T>(T arg)
        {
            T temp = arg;
            //...
            return temp;
        }
    }
    ```
</details>

<details>
    <summary><b>Answer</b></summary>

**B** is the _Generic Method Definition_.

The method in **A** is **_not_** generic just because it belongs to a generic type, or even because it has formal parameters whose types are the generic parameters of the enclosing type (in this case the enclosing type is `class GenericClass<T>`).

_A method is generic only if it has its own list of type parameters_.
</details>

## What are the advantages and disadvantages of generics?
<details>
    <summary><b>Advantages</b></summary>

- _Type Safety_ →  
    Generics shifts the burden of type-safety from you to the compiler. There is no need to write code to test for the correct data-type because it is     
    enforced at the compile-time. The need for type-casting and the possibility of run-time errors are reduced.

- _Increased Code Reusability_ →  
    There is no need to inherit from a base type and override members, the `List<T>` is ready for immediate use. For example, one can create a list of         
    strings or even integers with the following declaration:
    ```
    var integers = new List<int>();    // list of type int
    var strings = new List<string>();  // list of type string
    ```

- _Better Performance_ →  
    Generic collection types generally perform better for storing and manipulating value types because there is no need to box the value types.

- _Generic Delegates enable Type-Safe Callback_ →  
    Generic Delegates enable Type-Safe Callback without the need to create multiple delegate classes. For example, the [`Predicate<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.predicate-1) generic delegate allows you to create a method that implements your own search criteria for a particular type and to use your method with methods of the [`Array`](https://docs.microsoft.com/en-us/dotnet/api/system.array) type such as [`Find`](https://docs.microsoft.com/en-us/dotnet/api/system.array.find), [`FindLast`](https://docs.microsoft.com/en-us/dotnet/api/system.array.findlast), and [`FindAll`](https://docs.microsoft.com/en-us/dotnet/api/system.array.findall).

- _Generics streamline dynamically generated code_ →  
    When you use generics with dynamically generated code you do not need to generate the type. This increases the number of scenarios in which you can use lightweight dynamic methods instead of generating entire assemblies.

    For more information, see [How to: Define and Execute Dynamic Methods](https://docs.microsoft.com/en-us/dotnet/framework/reflection-and-codedom/how-to-define-and-execute-dynamic-methods) and [DynamicMethod](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.dynamicmethod)
</details>

<details>
    <summary><b>Disadvantages</b></summary>

- _No support for context-bound generic types_ →  
    .NET does not support context-bound generic types. A generic type can be derived from [`ContextBoundObject`](https://docs.microsoft.com/en-us/dotnet/api/system.contextboundobject), but trying to create an instance of that type causes a [`TypeLoadException`](https://docs.microsoft.com/en-us/dotnet/api/system.typeloadexception).

- _Enumerations cannot have generic type parameters_ →  
    An enumeration can be generic only incidentally for example, because it is nested in a generic type that is defined using C#. Browse [Enumerations](https://docs.microsoft.com/en-us/dotnet/standard/base-types/common-type-system#enumerations) for more details.

- _Lightweight dynamic methods cannot be generic_.

- A nested type that is enclosed in a generic type cannot be instantiated unless types have been assigned to the type parameters of all enclosing types. Another way of saying this is that in reflection, a nested type that is defined using these languages includes the type parameters of all its enclosing types. Browse [Nested Types](https://docs.microsoft.com/en-us/dotnet/api/system.type.makegenerictype?view=net-6.0#nested-types) for more details.
</details>