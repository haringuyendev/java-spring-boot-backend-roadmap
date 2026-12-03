# Lesson 04 — Methods and Parameter Passing

## Learning objectives

Design cohesive methods, understand parameters and return values, use overloading, and explain Java pass-by-value behavior.

## 1. Method anatomy

```java
static int add(int left, int right) {
    return left + right;
}
```

A method has modifiers, return type, name, parameters, and body. `void` means no value is returned.

## 2. Parameters are pass-by-value

Java always passes arguments by value. For an object argument, the copied value is the reference. A method can mutate the referenced object, but reassigning its local parameter does not change the caller's variable.

```java
static void rename(StringBuilder value) {
    value.append(" updated");
}

static void replace(StringBuilder value) {
    value = new StringBuilder("different");
}
```

The first method mutates the shared object. The second only reassigns its local parameter.

## 3. Overloading

Methods may share a name when parameter lists differ. Return type alone cannot distinguish overloads.

```java
static int max(int a, int b) { return a > b ? a : b; }
static long max(long a, long b) { return a > b ? a : b; }
```

Avoid overload sets that make calls ambiguous.

## 4. Cohesive method design

Prefer explicit names, small parameter lists, predictable return values, and limited side effects. Avoid boolean flags that radically change behavior; separate methods or meaningful types are often clearer.

Use BigDecimal for decimal monetary calculations and define a rounding policy.

## 5. Scope and static members

Local variables exist in their block. Instance methods operate on objects and can access instance state. Static methods belong to the class and do not have `this`.

## 6. Exercises

1. Normalize a non-empty input string and define invalid-input behavior.
2. Overload methods to calculate rectangle and circle area.
3. Return the maximum value in an array, defining behavior for empty arrays.
4. Demonstrate pass-by-value with a primitive and mutable object.
5. Refactor a long method into cohesive private methods.

## Challenge

Implement a Money value object with currency, addition, and comparison. Prevent accidental mixing of currencies.

## Interview checks

- Is Java pass-by-value?
- Can methods overload by return type alone?
- Static vs instance method?
- When return Optional?
- What makes a method cohesive?

## References

- [dev.java — Methods](https://dev.java/learn/classes-objects/methods/)
- [Java Language Specification](https://docs.oracle.com/javase/specs/)
