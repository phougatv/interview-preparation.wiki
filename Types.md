## What are statically-typed languages?
<details>
    <summary><b>Definition</b></summary>

A language is _statically-typed_ if the type of a variable is known at compile time. In other words, languages that have a [type system](https://en.wikipedia.org/wiki/Type_system) are called _statically-typed_ languages.

Simply put, variable types are _static_, meaning once you set a variable to a type, you cannot change it later during the execution. That is because _typing is associated with the variable rather than the value it refers to_.  
For example in C#:  
    
    System.String str = "Hello World";    //variable str statically-typed as System.String would throw an error
    str = 5;                              //since str is supposed to be a string only
    
</details>

<details>
    <summary><b>Pros</b></summary>

- Compile-time error checking
- Better performance
- One can get hints and documentation inside your IDE while one codes.
- Easier to find things (class/variable/interface etc.). Once can easily jump to the class or variable definition as well as to the implementation of an interface
</details>

## What are dynamically-typed languages?
<details>
    <summary><b>Definition</b></summary>

A language is _dynamically-typed_ if the type is associated with run-time values, and not named variables/fields/etc. This means as a programmer one can write a little quicker because you do not have to specify types every time. Examples → JavaScript, Perl, Ruby, Python, PHP etc.  
For example in JS this is a valid code and will run successfully:
    
    //Example 1
    var str = "Hello World";    
    str = 5;   
        
    //Example 2         
    var str = 4;
    str + "1";        //Output: 41
    str + 1;          //Output: 5
</details>

<details>
    <summary><b>Pros</b></summary>

- Less boilerplate code; more succinct/less verbose.
- Fast development cycles; Make changes and test it immediately (no compilation step)
- Less time debugging syntax and semantic errors.
</details>

## What are type conversions in C#?
<details>
    <summary><b>Answer</b></summary>

Because C# is a statically-type at compile-time, so after a variable is declared, it cannot be declared again or assigned a value of another type unless that type is implicitly convertible to the variable's type.

When one needs to copy a value into a variable or method parameter of another type. For example, when one have an `int` variable that you need to pass to a method whose parameter is typed as `double`. Or one might need to assign a class variable to a variable of an interface type (implemented by the said class).  
These kind of operations are called _type conversions_.
</details>

## What are the different types of _type-conversions_ in C#?
<details>
    <summary><b>Answer</b></summary>

There are basically 4 types of conversions.  
- Implicit Conversions →  
    No special syntax is required because the conversion always succeeds and no data will be lost. Examples includes conversions from smaller to larger integral types, and conversions from derived classes to base classes, [see detailed explanation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#102-implicit-conversions).
- Explicit Conversions (Casting/Cast) →  
    Explicit conversion require a [cast expression](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression). If a conversion cannot be made without a risk of losing information, the compiler requires that you perform an explicit conversion, which is called a cast. A cast is a way of explicitly informing the compiler that you intend to make the conversion and that you are aware that data loss might occur, or the cast may fail at run time.
- User-defined Conversions →  
    User-defined conversions are performed by special methods that you can define to enable explicit and implicit conversions between custom types that do not have a base class–derived class relationship. For more information, see [User-defined conversion operators](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
- Conversions with Helper classes →  
    To convert between non-compatible types, such as integers and `System.DateTime` objects, or hexadecimal strings and byte arrays, you can use the `System.BitConverter` class, the `System.Convert` class, and the `Parse` methods of the built-in numeric types, such as `Int32.Parse`.
</details>

## Why dev needs to specify explicit conversion and not implicit conversion OR Why snippet B gives compiler error and snippet A does not?
<details>
    <summary><b>Code snippet</b></summary>

- **A**
    ```
    Int16 i16 = Int16.MaxValue;
    Int32 i32 = i16;
    ```  
- **B**
    ```
    Int32 i32 = Int32.MaxValue;
    Int16 i16 = i32;
    ```
</details>

<details>
    <summary><b>Answer</b></summary>

**Code snippet A** tries to convert the value from current data-type (which is `Int16`) to the data-type (`Int32`) that is bigger in size, so no data will be lost and no special syntax is need to perform it, thus it is called implicit conversion.

Whereas in **code snippet B**, we are trying to perform a conversion where risk of data loss is involved, compiler knows this and thus requires you to perform an explicit conversion, also called _cast_. A _cast_ is a way of explicitly informing the compiler that you intend to make the conversion even though data loss might occur during it, or the cast may fail at run-time. This is how you perform a cast:  
    ```
    Int16 i16 = (Int16)i32; //explicit conversion or casting
    ```  
Without it the program will not compile and will give compile-time error.
</details>

## What will be output of the following code snippets and why?
<details>
    <summary><b>Code snippet</b></summary>

Consider the following 2 classes:  
    
    //class Animal
    public class Animal
    {
        public virtual void Eats()
        {
            Console.WriteLine($"GetType().Name" eats);
        }
    }

    //class Giraffe
    public class Giraffe
    {
        public void Runs()
        {
            Console.WriteLine("Giraffe runs");
        }
    }

- **A:**
    ```
    Animal animal = new Animal();
    Giraffe giraffe = (Giraffe)animal;
    giraffe.Runs();
    ```
- **B:**
    ```
    Giraffe giraffe_1 = new Giraffe();
    Animal animal = giraffe_1;
    Giraffe giraffe_2 = (Giraffe)animal;
    giraffe_2.Runs();
    ```
</details>

<details>
    <summary><b>Answer</b></summary>

- **A:**
    ```
    Animal animal = new Animal();
    Giraffe giraffe = (Giraffe)animal;
    giraffe.Runs();
    ```
    In some reference type conversions, the compiler cannot determine whether a cast will be valid. It is possible for a cast operation that compiles correctly to fail at run time. This will throw a `System.InvalidCastException` at line 2, because here a parent (general) type is tried to cast as a child (specific) type. To avoid this we must use `is` or `as` to check if a cast is valid and will be successful:
    ```
    public void DoSomethingIfAnimalIsGiraffe()
    {
        Animal animal = new Animal();
        if (!(animal is Giraffe)) //checks if animal is not a Giraffe
        {
            return;
        }

        //do something if the animal is a giraffe.
    }
    ```
- **B:**
    ```
    Giraffe giraffe_1 = new Giraffe();
    Animal animal = giraffe;
    Giraffe giraffe_2 = (Giraffe)animal;
    giraffe_2.Runs();
    ```
    This will be executed successfully, because the internal object remains `Giraffe` even though it has been passed around first as `Animal` and then `Giraffe`.
</details>

## What is boxing?
<details>
    <summary><b>Answer</b></summary>

Boxing is when a value of _value-type_ is converted to a _reference-type_.

![Boxing conversion](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/media/boxing-and-unboxing/boxing-operation-i-o-variables.gif)
borrowed from MSDN!
</details>

## What is un-boxing?
<details>
    <summary><b>Answer</b></summary>

Unboxing is an explicit conversion from the type `Object` to a value-type or from an interface type to a value-type that implements the interface.

Steps to keep in mind while unboxing →
- Checking the object instance is `not null`, because attempting to unbox a `null` causes a [NullReferenceException](https://docs.microsoft.com/en-us/dotnet/api/system.nullreferenceexception).
- Checking the object instance to make sure that it is a boxed value of the given value-type, because attempting to unbox a reference to an incompatible value-type causes an [InvalidCastException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidcastexception).
- Copying the value from the instance into the value-type variable.

![Unboxing](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/media/boxing-and-unboxing/unboxing-conversion-operation.gif)
borrowed from MSDN!
</details>

## Consider the following code snippet and tell if it is boxing or not, and why?
<details>
    <summary><b>Code snippet</b></summary>

    public class ExampleClass
    {
        public int IntProperty { get; set; }
    }

    public class Program
    {
        ExampleClass ec = new ExampleClass();
        object obj = ec;                        //Is it boxing?
    }
</details>

<details>
    <summary><b>Answer</b></summary>

Line 2 in class `Program.cs` of the above-mentioned code snippet is **not a boxing**, it is performing a _reference conversion_.  

A value of _reference-type_ is a _reference_. When a reference is assigned to a variable of type object, a copy of the reference is made in the storage location associated with the variable. This is a **reference conversion** and **not boxing**, because boxing happens when a _value_ of _value-type_ is converted to a _reference-type_.
</details>

## What is _pattern-matching_ technique?
<details>
    <summary><b>Answer</b></summary>

Pattern matching is a technique where you test an expression to determine if it has certain characteristics. C# provides [`is`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/is) operator and [`switch`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression) expression just to name a few.

For more details visit the following links:
- [Pattern matching overview](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching)
- [Tutorial: User pattern matching to build type-driven and data-driven algorithms](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/pattern-matching)
</details>