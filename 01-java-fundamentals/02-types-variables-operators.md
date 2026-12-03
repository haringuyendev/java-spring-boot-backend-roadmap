# Lesson 02 — Types, Variables, and Operators

## Learning objectives

Understand primitive and reference types, declarations, initialization, conversion, operators, and value equality versus reference identity.

## 1. Static typing

Every Java variable has a declared type. The compiler checks many type errors before execution.

```java
int quantity = 3;
double unitPrice = 19.95;
boolean active = true;
String productName = "Notebook";
```

Local variables must be definitely assigned before use.

## 2. Primitive types

| Type | Typical use | Example |
|---|---|---|
| byte | small integer | `byte level = 2;` |
| short | small/medium integer | `short year = 2026;` |
| int | general integer | `int count = 42;` |
| long | large integer | `long population = 8_000_000_000L;` |
| float | lower precision decimal | `float ratio = 0.5f;` |
| double | general floating point | `double price = 12.5;` |
| char | UTF-16 code unit | `char initial = 'A';` |
| boolean | logical value | `boolean enabled = false;` |

For money, do not use binary floating point as the storage model. Prefer BigDecimal with explicit scale and rounding, or integer minor units when appropriate.

## 3. Reference types

Classes, arrays, interfaces, and enums are reference types. A reference variable points to an object or is null.

```java
String first = "Spring";
String second = first;
```

Both variables refer to the same immutable String value. With mutable objects, changes through one reference may be observed through the other.

## 4. Operators

Arithmetic: `+ - * / %`  
Comparison: `== != < <= > >=`  
Logical: `&& || !`  
Assignment: `= += -= *= /=`  
Conditional: `condition ? a : b`

Use parentheses when precedence is not obvious. Integer division truncates toward zero:

```java
System.out.println(7 / 2);    // 3
System.out.println(7 / 2.0);  // 3.5
```

## 5. Conversion and overflow

Widening conversions are generally automatic; narrowing conversions need an explicit cast and can lose information.

```java
int whole = 10;
double decimal = whole;
int truncated = (int) 3.9; // 3
```

Integer arithmetic can overflow. Validate ranges and choose appropriate numeric types.

## 6. Equality

For primitives, `==` compares values. For references, `==` checks whether both point to the same object. Use `.equals()` for logical equality when implemented by the class.

```java
String a = new String("java");
String b = new String("java");
System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

Use `Objects.equals(a, b)` when either may be null.

## 7. Exercises

1. Convert Celsius to Fahrenheit.
2. Calculate line-item totals. Explain safe money representation.
3. Predict integer division and remainder for positive and negative operands.
4. Demonstrate integer overflow.
5. Compare separately created String objects with == and equals.

## Challenge

Implement a purchase-total function using BigDecimal. Define accepted scale, rounding point, and handling of negative quantities.

## Interview checks

- What are the eight primitive types?
- Primitive vs reference type?
- What does == mean for objects?
- Why is double unsuitable for money?
- What is integer overflow?

## References

- [Java Language Specification](https://docs.oracle.com/javase/specs/)
- [dev.java — Variables](https://dev.java/learn/language-basics/variables/)
- [BigDecimal API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html)
