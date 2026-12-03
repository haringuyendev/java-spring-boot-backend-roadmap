# Lesson 07 — Exceptions and Resource Management

## Learning objectives

Distinguish checked and unchecked exceptions, handle failures at the right boundary, create meaningful exceptions, and release resources safely.

## 1. Exception hierarchy

Throwable has two main branches: Error and Exception. Most application code should not attempt to recover from serious VM errors. Runtime exceptions are unchecked; checked exceptions must be caught or declared.

## 2. Handle exceptions where you add value

Catch when you can recover, add context, translate at a boundary, or clean up. Avoid catch-and-rethrow without adding value.

```java
try {
    int quantity = Integer.parseInt(input);
    process(quantity);
} catch (NumberFormatException ex) {
    System.err.println("Quantity must be a whole number.");
}
```

Do not expose stack traces or internal details to API clients.

## 3. Custom exceptions

```java
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String message) {
        super(message);
    }
}
```

Use domain exceptions when they communicate a meaningful failure. Avoid one exception class per trivial condition.

## 4. try-with-resources

Resources implementing AutoCloseable should normally use try-with-resources:

```java
try (var reader = Files.newBufferedReader(Path.of("input.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

The resource closes automatically, including when an exception occurs.

## 5. Exceptions at an API boundary

Map expected failures to contract-appropriate HTTP statuses. Examples: invalid input → 400; unauthenticated → 401; unauthorized → 403; missing resource → 404; unexpected error → 500. Exact mapping depends on the API.

Never return database passwords, tokens, stack traces, or sensitive data in error responses.

## 6. Exercises

1. Parse input and provide a useful validation message.
2. Read a text file using try-with-resources.
3. Create a domain exception for a business-rule violation.
4. Explain why catching Exception around an entire application is dangerous.
5. Design a stable API error response with code, message, and correlation identifier.

## Challenge

Implement a CSV import service that reports line-level validation errors, continues after recoverable bad rows, and fails safely for unreadable files. Define a maximum input size and avoid leaking file paths.

## Interview checks

- Checked vs unchecked exceptions?
- Error vs Exception?
- What is try-with-resources?
- When create a custom exception?
- Why not expose stack traces?

## References

- [Java Exceptions tutorial](https://dev.java/learn/exceptions/)
- [try-with-resources](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
