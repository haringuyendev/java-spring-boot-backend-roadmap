# Lesson 03 — Control Flow

## Learning objectives

Use conditionals, switch expressions, loops, and early returns to make program flow clear.

## 1. Conditional statements

```java
int age = 20;
if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

Conditions must evaluate to boolean. Java does not treat numbers or strings as truthy/falsy values.

## 2. Switch expression

```java
String type = "PREMIUM";
int discount = switch (type) {
    case "PREMIUM" -> 20;
    case "STANDARD" -> 10;
    default -> 0;
};
```

Switch expressions return values. Use exhaustive handling where possible, especially with enums.

## 3. Loops

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

int remaining = 3;
while (remaining > 0) {
    remaining--;
}

for (String name : names) {
    System.out.println(name);
}
```

Use for when index/count matters, while when a condition controls repetition, and enhanced for to iterate clearly over arrays and Iterable values.

## 4. break and continue

- `break` exits the nearest loop or switch.
- `continue` skips to the next loop iteration.

Avoid deeply nested control flow. Extract methods or use guard clauses where they improve readability.

## 5. Defensive control flow

```java
static String normalizeName(String name) {
    if (name == null || name.isBlank()) {
        throw new IllegalArgumentException("name is required");
    }
    return name.trim();
}
```

Validate boundary conditions early so the main path stays readable.

## 6. Exercises

1. Print whether a number is positive, negative, or zero.
2. Print a multiplication table.
3. Calculate factorial iteratively and validate the range.
4. Count vowels in a string.
5. Map order states to labels using a switch expression.

## Challenge

Build a console bank-account simulator with view balance, deposit, withdraw, and exit. Reject invalid amounts and prevent overdraft. Keep menu presentation separate from business rules.

## Interview checks

- When choose while over for?
- Difference between break and continue?
- Switch expression vs statement?
- Why are guard clauses useful?
- How avoid an infinite loop?

## References

- [dev.java — Control Flow](https://dev.java/learn/language-basics/branching/)
- [Java Language Specification](https://docs.oracle.com/javase/specs/)
