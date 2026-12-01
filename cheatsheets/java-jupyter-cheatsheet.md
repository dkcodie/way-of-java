# Java + Jupyter Kernel Quick Cheatsheet

## 1. Jupyter Cell & Keyboard Shortcuts
- `Shift + Enter` — Run current cell and move to next
- `Ctrl + Enter` — Run current cell and stay
- `Esc` then `A` / `B` — Insert cell Above / Below
- `Esc` then `M` / `Y` — Switch cell to Markdown / Code
- `Esc` then `D, D` — Delete selected cell

## 2. IJava / JJava Magics
| Magic | Purpose | Example |
|---|---|---|
| `%maven` | Resolve & load Maven artifact(s) | `%maven com.google.code.gson:gson:2.11.0` |
| `%%loadFromPOM` | Load dependencies from inline POM XML | `%%loadFromPOM` + `<dependencies>...</dependencies>` |
| `%mavenRepo` | Add custom Maven repository | `%mavenRepo jitpack https://jitpack.io` |
| `%jars` | Add local `.jar` files or globs | `%jars libs/*.jar` |
| `%classpath` | Add directories/jars to classpath | `%classpath target/classes` |

## 3. Rich Output (`display` / `render`)
```java
// Render HTML directly in Jupyter output
display("<b>Hello</b> <i>Jupyter</i>", "text/html");

// Render Markdown
display("## Summary\n- Item 1\n- Item 2", "text/markdown");

// Inspect an object's rendered representations
render(java.awt.Color.BLUE);
```

## 4. JShell Interactive Tips
- Statements inside a cell can omit a wrapping `class Main` and `public static void main`.
- A trailing expression without `;` automatically prints its result as the cell output (`Out[n]`).
- Redefining a variable, method, or class in a later cell updates it in the running JShell session.
- **Restart Kernel** clears all JShell variables, classes, and loaded `%maven` artifacts cleanly.

## 5. Modern Java Syntax Quick Reference (JDK 17–21)
```java
// Local type inference
var names = List.of("Ada", "Grace", "Linus");

// Text block
String json = """
        {
          "kernel": "java",
          "interactive": true
        }
        """;

// Record (immutable data carrier)
record Point(int x, int y) {}

// Switch expression
int days = switch (month) {
    case 2 -> 28;
    case 4, 6, 9, 11 -> 30;
    default -> 31;
};

// Pattern matching for instanceof
if (obj instanceof String s && !s.isBlank()) {
    System.out.println(s.toUpperCase());
}
```
