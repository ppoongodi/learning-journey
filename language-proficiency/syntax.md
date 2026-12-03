# C# vs Java vs JavaScript Quick Reference

## 1. Basic Syntax Comparison

| Concept | C# | Java | JavaScript |
|----------|----------|----------|----------|
| Print with new line | `Console.WriteLine("Hello");` | `System.out.println("Hello");` | `console.log("Hello");` |
| Print without new line | `Console.Write("Hello");` | `System.out.print("Hello");` | `process.stdout.write("Hello");` |
| Read user input | `Console.ReadLine();` | `Scanner.nextLine();` | `prompt("Enter name");` |
| Convert to uppercase | `str.ToUpper();` | `str.toUpperCase();` | `str.toUpperCase();` |
| Convert to lowercase | `str.ToLower();` | `str.toLowerCase();` | `str.toLowerCase();` |
| Replace text | `str.Replace("a","b");` | `str.replace("a","b");` | `str.replace("a","b");` |
| Find string length | `str.Length` | `str.length()` | `str.length` |
| Get character | `str[0]` | `str.charAt(0)` | `str.charAt(0)` |
| Check contains | `str.Contains("Hi")` | `str.contains("Hi")` | `str.includes("Hi")` |
| Remove spaces at ends | `str.Trim()` | `str.trim()` | `str.trim()` |

> **Note**
>
> - Java input requires creating a `Scanner` object first.
> - JavaScript's `prompt()` works in browsers.
> - Node.js typically uses the `readline` module for user input.

---

## 2. Variables and Data Types

| Concept | C# | Java | JavaScript |
|----------|----------|----------|----------|
| Integer | `int age = 25;` | `int age = 25;` | `let age = 25;` |
| Decimal | `double price = 25.5;` | `double price = 25.5;` | `let price = 25.5;` |
| String | `string name = "John";` | `String name = "John";` | `let name = "John";` |
| Boolean | `bool isValid = true;` | `boolean isValid = true;` | `let isValid = true;` |
| Constant | `const int x = 10;` | `final int x = 10;` | `const x = 10;` |

---

## 3. Conditions and Loops

| Concept | C# | Java | JavaScript |
|----------|----------|----------|----------|
| If Statement | `if (age > 18)` | `if (age > 18)` | `if (age > 18)` |
| Else Statement | `else` | `else` | `else` |
| For Loop | `for (int i = 0; i < 5; i++)` | `for (int i = 0; i < 5; i++)` | `for (let i = 0; i < 5; i++)` |
| While Loop | `while (i < 5)` | `while (i < 5)` | `while (i < 5)` |
| Switch Statement | `switch (value)` | `switch (value)` | `switch (value)` |

---

## 4. Functions / Methods

| Concept | C# | Java | JavaScript |
|----------|----------|----------|----------|
| Create Function | `void Greet()` | `void greet()` | `function greet()` |
| Return Integer | `int Add()` | `int add()` | `function add()` |
| Return Value | `return 10;` | `return 10;` | `return 10;` |
| Call Function | `Greet();` | `greet();` | `greet();` |

---

## 5. Example: Convert Text to Uppercase

### C#

```csharp
string name = "johnsmith";

Console.WriteLine(name.ToUpper());
```

### Java

```java
String name = "johnsmith";

System.out.println(name.toUpperCase());
```

### JavaScript

```javascript
let name = "poongodi";

console.log(name.toUpperCase());
```

### Output

```text
JOHNSMITH
```

---

## Key Takeaways

- **C#** and **Java** are strongly typed, object-oriented languages with very similar syntax.
- **JavaScript** is dynamically typed and commonly used for web development.
- String manipulation methods are mostly identical across all three languages.
- Loop and conditional syntax are nearly the same, making it easier to learn one after knowing another.
- Constants are declared using:
  - `const` in C#
  - `final` in Java
  - `const` in JavaScript

---
