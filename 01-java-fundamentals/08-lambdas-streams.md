# Lesson 08 — Lambdas and Stream API

## Learning objectives

Use functional interfaces, lambda expressions, method references, and streams to transform data clearly.

## 1. Functional interfaces

A functional interface has one abstract method. Common examples: Predicate<T>, Function<T,R>, Consumer<T>, Supplier<T>.

```java
Predicate<String> nonBlank = value -> value != null && !value.isBlank();
Function<String, Integer> length = String::length;
```

## 2. Lambda expressions

```java
Comparator<String> byLength = (left, right) ->
    Integer.compare(left.length(), right.length());
```

Use lambdas when they improve clarity. A named method may be better for complex logic.

## 3. Stream pipeline

A pipeline has a source, intermediate operations, and a terminal operation.

```java
List<String> activeNames = users.stream()
    .filter(User::isActive)
    .map(User::name)
    .sorted()
    .toList();
```

Intermediate operations are generally lazy. A terminal operation triggers processing.

Common operations: filter, map, flatMap, distinct, sorted, limit, reduce, collect, anyMatch, findFirst.

## 4. Avoid side effects

Do not mutate shared external state inside stream operations. Prefer transformations that return values. Do not assume parallel-stream ordering unless the required operation guarantees it.

Parallel streams are not automatically faster. Benchmark realistic workloads and understand thread-pool implications.

## 5. Optional

Optional represents a possibly absent value. It is often useful as a return type. Avoid using it indiscriminately for entity fields, parameters, or every nullable value.

## 6. Exercises

1. Filter orders by status.
2. Normalize and deduplicate names.
3. Group orders by customer ID.
4. Calculate a total using map and reduce.
5. Find whether any task is overdue.
6. Rewrite a nested loop with streams and compare readability.

## Challenge

Generate a report with count and total amount per order status. Define how cancelled/refunded orders are treated. Use immutable result objects and test empty input.

## Interview checks

- What is a functional interface?
- map vs flatMap?
- Intermediate vs terminal operations?
- Why are streams lazy?
- When avoid parallel streams?
- What does Optional communicate?

## References

- [dev.java — Lambda Expressions](https://dev.java/learn/lambdas/)
- [dev.java — Stream API](https://dev.java/learn/api/streams/)
- [Stream API docs](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
