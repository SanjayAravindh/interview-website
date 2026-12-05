# Java Language Fundamentals — Interview Reference

### Java 21 LTS Baseline

This note fills in the language-level foundations behind the deeper Java interview notes. It follows one small program from source to execution, then covers Java's types, variables, operators, control flow, methods, and arrays. For object-oriented design, modern language features, strings, generics, and JVM internals, continue with the companion notes linked below.

**Companion notes:**
- [`JVM_JMM_Notes.md`](JVM_JMM_Notes.md) — bytecode, class loading, runtime memory, JIT, garbage collection, and the Java Memory Model
- [`java-8-11-17-21.md`](java-8-11-17-21.md) — LTS releases, `var`, records, sealed types, pattern matching, switch expressions, and JPMS
- [`java-oops.md`](java-oops.md) — classes, constructors, initialization, access, inheritance, dispatch, equality, and object design
- [`java-strings-course.md`](java-strings-course.md) — String pool, concatenation, text blocks, Unicode, formatting, and sensitive text
- [`java-generics.md`](java-generics.md) — generics, erasure, wildcards, and PECS
- [`java-collections.md`](java-collections.md) — collection APIs, `equals`/`hashCode`, wrapper caches, and array utilities

---

## Table of Contents

1. [From Source Code to a Running Program](#1-from-source-code-to-a-running-program)
2. [Names, Packages, Imports, and Source Files](#2-names-packages-imports-and-source-files)
3. [Lexical Building Blocks](#3-lexical-building-blocks)
4. [Types, Variables, and Assignment](#4-types-variables-and-assignment)
5. [Expressions, Operators, and Numeric Rules](#5-expressions-operators-and-numeric-rules)
6. [Control Flow](#6-control-flow)
7. [Methods and Parameter Passing](#7-methods-and-parameter-passing)
8. [Arrays](#8-arrays)
9. [Quick Interview Checks](#quick-interview-checks)

---

## 1. From Source Code to a Running Program

Java source is compiled to **class-file bytecode**. A JVM implementation for the target operating system and processor loads and executes that bytecode, interpreting it and compiling frequently used code to native machine code with its JIT compiler. That platform-specific JVM is what makes the same `.class` files portable; “write once, run anywhere” does not mean Java source runs directly on every device.

```text
Hello.java --javac--> Hello.class (bytecode) --java/JVM--> program
```

- **JDK**: development kit. It includes tools such as `javac`, plus a runtime environment.
- **JRE**: runtime components needed to run Java applications. Modern JDK distributions do not always ship a separately named JRE installation.
- **JVM**: the virtual machine that loads, verifies, and executes class files. Its implementation is platform-specific.

Compile and run a simple class:

```sh
javac Hello.java
java Hello
```

`javac` produces `Hello.class`; `java` starts the JVM and launches the class. Do not pass the `.class` suffix to the launcher. For a multi-package application, the classpath (`-cp`/`--class-path`) tells tools where to find classes and JARs. JPMS applications can use a module path instead; the distinction and module descriptors are covered in [`java-8-11-17-21.md`](java-8-11-17-21.md#12-java-platform-module-system-jpms).

The conventional entry point is:

```java
public static void main(String[] args) {
    System.out.println("Hello");
}
```

`public` makes it launchable, `static` means the launcher does not need to construct an instance, `void` means it returns no value, and `String[] args` receives command-line arguments. `String... args` is equivalent at the declaration site. Newer Java releases support additional launch forms, but this remains the portable interview answer.

---

## 2. Names, Packages, Imports, and Source Files

Packages group types and provide a namespace. A package declaration, when present, comes before imports and type declarations:

```java
package com.example.billing;

import java.math.BigDecimal;
import static java.util.Objects.requireNonNull;

public class Invoice {
    // ...
}
```

`import` lets source refer to a type by its simple name; it does not copy or load that class by itself. `import static` makes static members available by simple name. Types in `java.lang` (such as `String`) are implicitly available. A wildcard import (`java.util.*`) imports accessible types in that package, not its subpackages. Imports do not resolve two same-named types automatically; qualify one with its package name.

With the usual file-based compilation model, a compilation unit has at most one top-level `public` type, and its filename must match that public type (`Invoice.java`). A file may also contain package-private top-level types. This rule makes public types predictable to find; it does not mean every Java type must be public or have its own file.

Naming conventions are conventions rather than syntax: `UpperCamelCase` for classes and interfaces, `lowerCamelCase` for methods and variables, `UPPER_SNAKE_CASE` for constants, and lowercase package names (often reverse-domain names). Identifiers are case-sensitive. They cannot be a keyword, cannot contain whitespace, and cannot start with a digit. Java identifiers support Unicode, though simple ASCII names are easier to read and maintain.

Use `//` for a line comment, `/* ... */` for a block comment, and `/** ... */` for documentation comments consumed by the Javadoc tool. Comments do not nest as block comments. Document public API contracts, parameters, return values, and thrown exceptions when that helps callers use the API correctly.

---

## 3. Lexical Building Blocks

### Keywords, contextual keywords, and literals

Keywords such as `class`, `return`, and `while` have fixed language meaning and cannot be used as identifiers. Some newer words (including `var`, `record`, `sealed`, and `yield`) are **contextual keywords**: they have special meaning only in particular grammatical positions, so they can still be legal identifiers elsewhere. `const` and `goto` are reserved but unused. The Java release notes cover where modern constructs such as records, sealed types, and `yield` apply.

Literals write values directly in source:

```java
int decimal = 42;
int binary = 0b101010;
int hex = 0x2A;
int octal = 052;                 // 42 decimal; leading zero means octal
long grouped = 9_000_000_000L;
double rate = 1.25e2;
char letter = '\u0041';
String message = "line one\nline two";
String query = """
    select id, name
    from customer
    """;
```

Underscores can group digits but cannot appear at the edges of a numeral, beside the decimal point, or beside a suffix. Integer literals are `int` by default (or `long` with `L`); floating literals are `double` by default (or `float` with `F`). A `char` is one UTF-16 code unit, not necessarily a complete Unicode character: some Unicode code points require a surrogate pair. Escape sequences such as `\n`, `\t`, `\\`, and `\"` represent special characters. Text blocks are multiline String literals; see the strings note for their details.

### Operators and separators at a glance

Punctuation such as `()`, `{}`, `[]`, `;`, `.`, and `,` separates and groups declarations and expressions. Operators perform arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`<`, `==`), boolean logic (`&&`, `||`, `!`), bit operations (`&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`), assignment (`=` and compound forms), and other operations such as `?:`, `instanceof`, and `new`. Their precedence and evaluation rules are covered in the next section.

---

## 4. Types, Variables, and Assignment

Java has eight primitive types. Their sizes below are fixed by the language, not the machine:

| Type | Width / range |
|---|---|
| `byte` | 8-bit signed: −128 to 127 |
| `short` | 16-bit signed: −32,768 to 32,767 |
| `int` | 32-bit signed: −2³¹ to 2³¹−1 |
| `long` | 64-bit signed: −2⁶³ to 2⁶³−1 |
| `char` | 16-bit unsigned UTF-16 code unit: 0 to 65,535 |
| `float` | 32-bit IEEE 754 binary floating point |
| `double` | 64-bit IEEE 754 binary floating point |
| `boolean` | `true` or `false`; representation size is not specified by the language |

The integer primitives other than `char` are signed two's-complement values; Java has no unsigned integer primitive types. Floating-point types have finite precision and include infinities, NaN, and signed zero. Choose `BigDecimal` for decimal calculations that require explicit decimal rounding, such as money; use `BigInteger` for integers larger than `long`. Neither is a primitive.

Every variable has a declared type. The compiler checks assignments against that type. A variable can hold a primitive value or, for a reference type, a reference to an object or `null`. Classes, interfaces, arrays, enums, and records are reference types.

```java
int count = 3;                 // primitive local
String name = "Ada";           // reference local
int[] scores = new int[3];     // array is an object
```

Variable kinds differ in where their values live and how they are initialized:

- **Local variables and parameters** have no automatic default value; assign them before reading them. The compiler enforces definite assignment.
- **Instance fields** belong to an object. **Static fields** belong to the class. Fields receive default values (`0`, `false`, or `null`) before initialization code runs.
- A local variable exists within its block's scope. A nested local may not redeclare a local whose scope includes that point. A field can be shadowed by a local or parameter; use `this.field` or `ClassName.field` to make the field explicit.
- `final` means a variable can be assigned only once. A `final` reference cannot point to a different object, but the referenced object may still be mutable. A captured local in a lambda or local class must be final or **effectively final** (assigned once and never reassigned).
- `var` asks the compiler to infer the type of a local variable from its initializer. It is not dynamic typing, cannot be used for fields or method parameters, and needs an initializer. See the modern Java note for its complete limits.

### Primitive conversions and casts

Widening conversions, such as `int` to `long`, preserve the value. Narrowing conversions, such as `long` to `int`, can discard high bits and change the result; Java requires an explicit cast in most cases:

```java
long total = 3;             // widening: safe
int truncated = (int) 3.9;  // narrowing: result is 3, fraction discarded
```

Floating-to-integer casts truncate toward zero, not toward negative infinity. An assignment or compound assignment does not generally make a narrowing conversion safe; a compound form has a conversion step that a plain binary expression does not:

```java
byte b = 1;
// b = b + 1;   // compile error: expression is int
b += 1;         // legal: compound assignment includes a cast back to byte
```

Reference casts are checked at runtime. Casting an object to an incompatible reference type throws `ClassCastException`; `instanceof` can test compatibility first. Pattern matching for `instanceof` and `switch` is covered in the modern Java note.

---

## 5. Expressions, Operators, and Numeric Rules

### Promotion and arithmetic

For most binary arithmetic, `byte`, `short`, and `char` operands are promoted to `int`. If either operand is `double`, the operation is `double`; otherwise `float`, then `long`, then `int` is selected. The result is not automatically narrowed back to a smaller variable type.

Integer division discards the fractional part by truncating toward zero: `7 / 2 == 3`, and `-7 / 2 == -3`. The remainder has the sign of the dividend: `-7 % 2 == -1`. Division or remainder by integer zero throws `ArithmeticException`; floating-point division by zero instead produces infinity or NaN. Integer overflow wraps around silently. Use `Math.addExact`, `subtractExact`, `multiplyExact`, or `toIntExact` when overflow should fail loudly.

Floating-point values approximate many decimal fractions. For example, `0.1 + 0.2` is not exactly `0.3`. NaN is unequal to every value, including itself; use `Double.isNaN(x)`. Positive and negative zero compare equal with `==`, though operations such as reciprocal can distinguish them. `strictfp` is obsolete for modern Java: floating-point expressions are always evaluated strictly since Java 17.

### Equality and boolean logic

For primitives, `==` compares values. For references, `==` tests whether both references point to the same object. Use `equals` for logical object equality when the type defines it; details and contracts are in the OOP and collections notes. Boxing converts between primitives and wrapper objects (for example `int` and `Integer`); unboxing converts back and throws `NullPointerException` if the wrapper is `null`. Do not rely on wrapper identity or caches when comparing boxed values.

`&&` and `||` short-circuit: the right operand is evaluated only when needed. `&` and `|` also work on booleans but always evaluate both sides; on integral values they are bitwise operators. This matters when an expression has side effects or the second condition would fail if evaluated.

### Boxing and wrapper caches

Autoboxing converts a primitive to its wrapper (`int` to `Integer`); unboxing converts back and throws `NullPointerException` when the wrapper is `null`. Wrapper objects are references, so `==` checks identity while `equals` checks the wrapped value.

For boxing constant values in the range **−128 through 127**, Java guarantees reuse of identical wrapper references for the integral wrapper types. `Character` values from `\u0000` through `\u007f` are also guaranteed to be reused, and booleans use the canonical `Boolean.TRUE` and `Boolean.FALSE` objects. Implementations may cache additional values, so do not rely on any wider range.

```java
Integer a = 127;
Integer b = 127;
System.out.println(a == b);       // true: guaranteed cached range

Integer x = 1000;
Integer y = 1000;
System.out.println(x == y);       // do not rely on this being true
System.out.println(x.equals(y));  // true: same wrapped value
```

Compare wrapper values with `equals` (or unbox them when null is impossible), not `==`. The collections note has additional cache examples and explains why identity comparisons can appear to work in tests with small values.

### Precedence, associativity, and evaluation order

Precedence determines how an expression groups (`a + b * c` groups as `a + (b * c)`). Parenthesize when grouping is not obvious. Associativity resolves operators of the same precedence: subtraction groups left-to-right (`a - b - c` means `(a - b) - c`), while assignment groups right-to-left (`a = b = c`).

Java evaluates operands from left to right. For a method call, the target and argument expressions are evaluated left to right before the method is invoked. Short-circuit operators are the exception to evaluating every operand. Do not use precedence tricks or side effects in dense expressions; split them into named intermediate steps.

### Increment and conditional expressions

`++x` increments and then yields the new value; `x++` yields the old value and then increments. Avoid embedding either in larger expressions where the order is hard to see. The ternary operator `condition ? first : second` evaluates only the selected branch. Its result type is determined from both branch types using Java's conditional-expression conversion rules, so mixed primitive/wrapper or numeric branches can trigger promotion or unboxing.

The `+` operator adds numbers or concatenates when either operand is a String. Concatenation in a loop can create many intermediate strings; use `StringBuilder` when building a result incrementally. See the strings note for concatenation details.

---

## 6. Control Flow

`if`/`else` selects among branches. Traditional `switch` statements select a matching case; modern switch expressions return a value and use `yield` when a block arm needs to return one. The modern Java note covers expression syntax, exhaustive switches, pattern matching, guards, and `case null`.

The loop forms are:

```java
for (int i = 0; i < values.length; i++) { /* indexed iteration */ }
for (String value : values) { /* each array/Iterable element */ }
while (ready()) { /* test before each pass */ }
do { /* body runs at least once */ } while (ready());
```

`break` exits the nearest loop or switch; `continue` starts the next loop iteration. A labelled `break` or `continue` can target an enclosing labelled loop, but is rarely clearer than extracting a method or restructuring the loop. `return` exits the current method, optionally with a value. The compiler rejects unreachable statements and many impossible catch clauses; it also checks that every path in a non-void method returns a value.

---

## 7. Methods and Parameter Passing

A method declaration has modifiers, a return type (or `void`), a name, parameters, and a body. Parameters are local variables initialized from the caller's argument values. A method signature for overloading is based on the method name and parameter types—not the return type alone.

Overloads are selected at compile time using the argument expressions' compile-time types. In broad terms, Java prefers applicable fixed-arity methods with conversions such as primitive widening before boxing, and considers varargs as a later fallback. Ambiguous best matches are compile errors. Constructors and the deeper overload-resolution rules are covered in the OOP note.

Java is **always pass-by-value**. For an object parameter, the copied value is a reference:

```java
static void change(int n, StringBuilder text) {
    n = 99;                  // caller's int is unchanged
    text.append("!");        // mutates the shared object
    text = new StringBuilder("new"); // caller's reference is unchanged
}
```

Varargs (`String... values`) are treated as an array parameter and allow zero or more arguments. A recursive method uses the call stack; deep or unbounded recursion can exhaust it and throw `StackOverflowError`. Prefer an iterative approach when depth can scale with untrusted input.

---

## 8. Arrays

Arrays have a fixed length after creation, are objects, and use zero-based indexes. Each element receives its type's default value. Reading or writing outside `0` through `length - 1` throws `ArrayIndexOutOfBoundsException`.

```java
int[] values = new int[3];       // {0, 0, 0}
int[][] grid = new int[2][3];    // rectangular shape
int[][] jagged = {{1}, {2, 3}}; // rows may have different lengths
```

Java's multidimensional arrays are arrays of arrays, so each row can have a different length or be `null`. Use `array.length` (a field, not a method). Array assignment is covariant: a `String[]` can be stored in an `Object[]` variable. The JVM still remembers the actual component type, so storing an `Integer` through that `Object[]` reference throws `ArrayStoreException` at runtime. Generics avoid this particular unsoundness by rejecting incompatible assignments at compile time; see the generics note.

Use `clone`, `Arrays.copyOf`, or `System.arraycopy` to copy arrays. These copy element values; for reference arrays, the elements are references, so the objects are still shared (a shallow copy). `Arrays.equals` compares one-dimensional contents, while `Arrays.deepEquals` compares nested arrays recursively. The collection note covers these utility methods and the fixed-size view returned by `Arrays.asList`.

---

## Quick Interview Checks

1. **Does Java compile straight to machine code?** No. `javac` emits bytecode; a platform-specific JVM executes it and may JIT-compile hot code.
2. **Does `long x = 1;` need a cast?** No. The `int` literal widens to `long`.
3. **What are `-7 / 2` and `-7 % 2`?** `-3` and `-1`; integer division truncates toward zero and remainder follows the dividend's sign.
4. **Why does `byte b = 1; b = b + 1;` fail while `b += 1;` compiles?** Binary arithmetic promotes `b` to `int`; compound assignment includes an implicit cast to the left-hand type.
5. **Does assigning an object argument to a new object inside a method replace the caller's variable?** No. The parameter received a copy of the reference. Mutating the referenced object is visible to the caller; reassigning the parameter is not.
6. **Are `int[][]` rows guaranteed to have equal lengths?** No. A multidimensional array is an array of arrays.

---

*End of Java Language Fundamentals — Java 21 LTS Baseline.*
