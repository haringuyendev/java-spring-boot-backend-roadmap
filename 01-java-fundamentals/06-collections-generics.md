# Lesson 06 — Collections and Generics

## Learning objectives

Choose appropriate collection types, understand equality/hashing, write generic code, and avoid common pitfalls.

## 1. Core interfaces

- `List`: ordered sequence; duplicates allowed.
- `Set`: unique elements according to equality semantics.
- `Queue` / `Deque`: queue/deque operations.
- `Map`: key-value associations; keys are unique.

Common implementations: ArrayList, LinkedList, HashSet, TreeSet, HashMap, TreeMap. Choose based on required behavior, not habit.

## 2. Example

```java
List<String> names = new ArrayList<>();
names.add("An");
names.add("Binh");

Set<String> uniqueNames = new HashSet<>(names);

Map<String, Integer> scores = new HashMap<>();
scores.put("An", 90);
scores.put("Binh", 85);
```

Program to interfaces where practical.

## 3. Equality and hashing

Hash-based collections rely on equals and hashCode. If two objects are equal, they must have the same hash code. Do not mutate fields used in hashing while an object is a map key or set element.

## 4. Generics

Generics provide compile-time type safety and reduce casts.

```java
public class Box<T> {
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}
```

Java generics use type erasure. Learn bounded parameters, wildcards, and PECS: producer extends, consumer super.

```java
static double sum(List<? extends Number> values) {
    return values.stream().mapToDouble(Number::doubleValue).sum();
}
```

## 5. Complexity intuition

- ArrayList indexed access: O(1); middle insertion/removal: O(n).
- HashMap average lookup: O(1), with implementation and worst-case caveats.
- TreeMap operations: O(log n).
- LinkedList indexed access: O(n).

Big-O describes growth, not performance by itself.

## 6. Exercises

1. Count word frequency with Map.
2. Remove duplicates while preserving insertion order.
3. Sort custom objects by two fields.
4. Implement a generic pair/result wrapper.
5. Explain why mutating a hash key is dangerous.

## Challenge

Build an in-memory inventory index: lookup by SKU, sorted product listing, category search. Define uniqueness and test duplicate SKUs.

## Interview checks

- List vs Set vs Map?
- ArrayList vs LinkedList?
- HashMap vs TreeMap?
- Why must equals and hashCode agree?
- What does ? extends T mean?
- What is type erasure?

## References

- [Java Collections Framework](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-index.html)
- [dev.java — Collections](https://dev.java/learn/api/collections-framework/)
