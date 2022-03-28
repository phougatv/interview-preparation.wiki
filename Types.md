## 1. What are statically-typed languages?
<details>
    <summary><b>Answer</b></summary>

Statically-typed languages have a [type system](https://en.wikipedia.org/wiki/Type_system). Simply put, variable types are _static_, meaning once you set a variable to a type, you cannot change it later during the execution. That is because _typing is associated with the variable rather than the value it refers to_.  
For example in C#:  
    
    System.String str = "Hello World";    //variable str statically-typed as System.String would throw an error
    str = 5;                              //since str is supposed to be a string only
    
</details>

## 2. What are type conversions in C#?
<details>
    <summary><b>Answer</b></summary>

Because C# is a statically-type at compile-time, after a variable is declared, it cannot be declared again or assigned a value of another type unless that type is implicitly convertible to the variable's type.

When one needs to copy a value into a variable or method parameter of another type. For example, when one have an `int` variable that you need to pass to a method whose parameter is typed as `double`. Or one might need to assign a class variable to a variable of an interface type (implemented by the said class).  
These kind of operations are called _type conversions_.
</details>

## 3. What are the different types of conversion in C#?
<details>
    <summary><b>Answer</b></summary>

There are basically 4 types of conversions.  
- Implicit Conversions →  
    No special syntax is required because the conversion always succeeds and no data will be lost. Examples includes conversions from smaller to larger integral types, and conversions from derived classes to base classes, [see detailed explanation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#102-implicit-conversions).
- Explicit Conversions (Casting/Casts) →  
    Explicit conversion require a [cast expression](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression). Casting is required when information might be lost in the conversion, or when the conversion might not succeed for other reasons. Typical examples include numeric conversion to a type that has less precision or a smaller range, and conversion of a base class instance to a derived class.
- User-defined Conversions →  
    User-defined conversions are performed by special methods that you can define to enable explicit and implicit conversions between custom types that do not have a base class–derived class relationship. For more information, see [User-defined conversion operators](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
- Conversions with Helper classes →  
    To convert between non-compatible types, such as integers and `System.DateTime` objects, or hexadecimal strings and byte arrays, you can use the `System.BitConverter` class, the `System.Convert` class, and the `Parse` methods of the built-in numeric types, such as `Int32.Parse`.
</details>

## 4. Why dev needs to specify explicit conversion and not implicit conversion OR Why snippet B gives compiler error and snippet A does not?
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

In **code snippet A**, moving the value from current data-type to the data-type that is bigger in size will require no special syntax and no data will be lost, thus it is called implicit conversion.

Whereas in **code snippet B**, we are trying to move a value of data-type that is smaller in size than the current data-type. The compiler can do this, and if this succeeds then the result might end in data loss or the conversion might not succeed at all for various other reasons. Now, the compiler wants to know if we understand the risks of this conversion. According to the **snippet B** the compiler knows that we don't understand the risks and thus gives a compile-time error. We then have to tell the compiler explicitly that we understand the risks and want to move ahead with the conversion then we have to explicitly inform the compiler as follows:  
    ```
    Int16 i16 = (Int16)i32; //explicit conversion or casting
    ```
</details>