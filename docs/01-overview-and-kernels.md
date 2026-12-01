# Jupyter Java Kernels: Overview & Architecture

## 1. How a Jupyter Java Kernel Works

Unlike traditional compiled Java workflows (`javac` -> `java`), Jupyter Java kernels use **JShell** (the Java REPL introduced in JDK 9 via `jdk.jshell`) wrapped in a **Jupyter messaging server** (ZeroMQ sockets handling `execute_request`, `complete_request`, `inspect_request`, etc.).

```text
+-------------------+     ZeroMQ (JSON)     +-----------------------------+
| JupyterLab /      | <-------------------> | Java Jupyter Kernel         |
| VS Code Notebook  |                       |  - Kernel Wire Protocol     |
+-------------------+                       |  - Magics (%maven, %jars)   |
                                            |  - Display / MIME Renderers |
                                            |  - JShell Execution Engine  |
                                            +-----------------------------+
```

When you run a notebook cell:
1. Jupyter sends the cell text to the kernel over ZeroMQ.
2. Any **line magics** (`%maven`, `%jars`, `%classpath`) or **cell magics** (`%%loadFromPOM`) are intercepted and executed before Java compilation.
3. The remaining Java snippets are evaluated sequentially by **JShell** in the same persistent JVM process.
4. Standard output (`System.out`), errors (`System.err`), return values, and rich MIME objects (`display(...)`) are returned to the notebook UI.

---

## 2. Comparing Java Kernels

| Kernel | Engine | Active Support | Key Strengths | Notes |
|---|---|---|---|---|
| **JJava** (`dflib/jjava`) | JShell (JDK 11–21+) | Active (recommended) | Modern fork of IJava; works cleanly on JDK 17 & 21; compatible with IJava magics | Best default choice for modern Java |
| **IJava** (`SpencerPark/IJava`) | JShell (JDK 9+) | Older / original | Pioneered `%maven`, `%%loadFromPOM`, `display()`, `render()` | Needs extra `--add-opens` flags on JDK 16+ |
| **Ganymede** (`allen-ball/ganymede`) | JShell | Maintained | Built-in Maven/Ivy dependency support and `@` / magic helpers | Slightly different magic syntax |
| **JBang Jupyter** | JBang + JShell | Maintained | Great if you already use `jbang` scripts & `//DEPS` directives | Ties closely to JBang CLI |

> **Recommendation:** Use **JJava** for new setups on JDK 17 or JDK 21. All notebooks in `courses/` use standard JShell-compatible Java plus standard `%maven` / `display()` conventions compatible with both **JJava** and **IJava**.

---

## 3. What Changes vs. Standard `.java` Files?

Inside a Jupyter Java notebook:
- **No boilerplate required:** You can write statements directly without wrapping them in `public class Main { public static void main(String[] args) { ... } }`.
- **Incremental state:** Variables, methods, and classes defined in Cell 1 remain available in Cell 2, Cell 3, etc.
- **Expression auto-printing:** If the last snippet in a cell is an expression without a trailing semicolon (e.g. `2 + 3` or `list.size()`), JShell evaluates it and Jupyter displays the result.
- **Redefinition is allowed:** Running a cell again or redefining a method/class replaces the previous definition in the JShell session.
- **Access modifiers on top-level snippets:** Top-level `public` / `private` / `static` modifiers on variables or methods are ignored or adjusted by JShell, though modifiers *inside* a class or record behave normally.
