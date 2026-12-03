# Lesson 01 — Java Introduction and Toolchain

## Learning objectives

Explain Java's source-to-runtime flow, distinguish JDK/JVM/bytecode, compile and run a class, and use a debugger.

## 1. What is Java?

Java is a statically typed, object-oriented language that compiles source into JVM bytecode. A compatible Java runtime executes that bytecode. This separation helps Java applications run across operating systems.

## 2. JDK, JVM, and bytecode

- **JDK:** development kit with compiler and development tools plus runtime components.
- **JVM:** executes bytecode and manages runtime concerns such as memory and garbage collection.
- **Bytecode:** platform-neutral instructions stored in .class files.
- **JRE:** historical term for a runtime distribution. For development, install a JDK.

```text
Hello.java --javac--> Hello.class --JVM--> program output
```

The JVM can interpret bytecode and use Just-In-Time compilation for frequently executed code.

## 3. Verify your JDK

Install a supported JDK LTS distribution. Check current Java support and Spring Boot compatibility before selecting a version.

```bash
java -version
javac -version
```

Both commands should resolve to the JDK you intend to use. When terminal and IDE disagree, inspect PATH, JAVA_HOME, and IDE project settings.

## 4. First program

Create `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Backend Developer!");
    }
}
```

Compile and run:

```bash
javac Hello.java
java Hello
```

`main` is the entry point. `String[] args` receives command-line arguments. `System.out.println` writes a line to standard output.

## 5. Maven structure

```text
my-app/
  pom.xml
  src/
    main/java/
    main/resources/
    test/java/
    test/resources/
```

Maven provides dependency management and repeatable builds. Learn its lifecycle: validate, compile, test, package, verify, install, deploy. Understand groupId, artifactId, and version.

## 6. Comparison with .NET

| Java | .NET |
|---|---|
| JDK | .NET SDK |
| JVM | CLR |
| Java bytecode | CIL/IL |
| Maven / Gradle | MSBuild / NuGet |
| javac | C# compiler toolchain |
| JAR | Common Java packaging artifact; not identical to a .NET assembly |

## 7. Common mistakes

- Installing only a runtime when a compiler is needed.
- Having multiple JDKs and using different versions in terminal and IDE.
- Confusing Java packages with Maven artifact coordinates.
- Copying build files without understanding the source layout.

## 8. Exercises

1. Print your name, goal, and Java runtime version.
2. Accept two command-line arguments and print a greeting.
3. Introduce a syntax error and explain the compiler diagnostic.
4. Compile a class in a package and run it by fully qualified name.
5. Create a minimal Maven project and run its test lifecycle.

## Challenge

Create a CLI program accepting `--name <value>` and `--goal <value>`. Validate missing arguments and print a helpful usage message. Keep parsing logic separate from output logic.

## Interview checks

- Difference between JDK and JVM?
- What is bytecode?
- Why can bytecode run on multiple operating systems?
- What happens during compilation and execution?
- What problem does Maven solve?

## References

- [dev.java — Learn Java](https://dev.java/learn/)
- [Java launcher](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)
- [javac](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html)
- [Maven Getting Started](https://maven.apache.org/guides/getting-started/)
