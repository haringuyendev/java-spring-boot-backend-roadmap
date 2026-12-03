# Lesson 05 — Object-Oriented Programming

## Learning objectives

Apply encapsulation, abstraction, inheritance, and polymorphism; use interfaces and composition; model domain concepts without overengineering.

## 1. Classes and objects

A class defines state and behavior. An object is an instance.

```java
public class BankAccount {
    private final String accountId;
    private long balanceInCents;

    public BankAccount(String accountId, long openingBalanceInCents) {
        if (accountId == null || accountId.isBlank()) {
            throw new IllegalArgumentException("accountId is required");
        }
        if (openingBalanceInCents < 0) {
            throw new IllegalArgumentException("opening balance cannot be negative");
        }
        this.accountId = accountId;
        this.balanceInCents = openingBalanceInCents;
    }

    public long balanceInCents() { return balanceInCents; }

    public void deposit(long amountInCents) {
        if (amountInCents <= 0) throw new IllegalArgumentException("amount must be positive");
        balanceInCents = Math.addExact(balanceInCents, amountInCents);
    }
}
```

The state is private and changes only through methods that enforce invariants.

## 2. Encapsulation

Encapsulation protects invariants by controlling access to state. Do not automatically generate public getters and setters for every field; decide what state should be visible and which transitions are valid.

## 3. Abstraction and interfaces

An interface defines a contract:

```java
public interface PaymentGateway {
    PaymentResult charge(PaymentRequest request);
}
```

Multiple implementations can satisfy the contract. Application logic can depend on the abstraction, not a specific provider.

## 4. Inheritance and polymorphism

Inheritance models an “is-a” relationship. Overridden methods are selected according to the runtime object's type. Use `@Override` to make intent explicit.

Prefer composition when behavior can be assembled from collaborators. Deep inheritance can create tight coupling and fragile hierarchies.

## 5. Records and enums

Records are concise data carriers with generated accessors, equals, hashCode, and toString. They are shallowly immutable; mutable objects stored inside can still be changed.

```java
public record CreateTaskRequest(String title, String description) {}
public enum TaskStatus { TODO, IN_PROGRESS, DONE }
```

## 6. SOLID overview

- **S — Single Responsibility:** one reason to change.
- **O — Open/Closed:** extend behavior without constantly modifying stable code.
- **L — Liskov Substitution:** implementations honor base-contract expectations.
- **I — Interface Segregation:** clients should not depend on unused methods.
- **D — Dependency Inversion:** high-level policy depends on abstractions.

Treat these as design heuristics, not mechanical rules.

## 7. .NET comparison

| Java | C# / .NET |
|---|---|
| class/interface | class/interface |
| record | record |
| package | namespace |
| constructor injection | constructor injection |
| final field | readonly field |
| checked exceptions | no direct equivalent |

## 8. Exercises

1. Model Patient and Appointment with fictional data only.
2. Design NotificationSender with email and SMS implementations.
3. Refactor a class with unrelated responsibilities.
4. Demonstrate polymorphism through an interface.
5. Explain why composition may beat a deep inheritance tree.

## Challenge

Model appointment scheduling. Enforce valid state transitions and prevent overlapping appointments for one clinician in a domain service. Keep persistence and HTTP concerns outside domain entities.

## Interview checks

- Four pillars of OOP?
- Interface vs abstract class?
- Composition vs inheritance?
- What does final mean for class, method, and field?
- What is polymorphism?
- What are SOLID principles?

## References

- [dev.java — Classes and Objects](https://dev.java/learn/classes-objects/)
- [Java Records](https://docs.oracle.com/en/java/javase/21/language/records.html)
