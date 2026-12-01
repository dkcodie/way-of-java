# Magics, Dependencies, and Rich Display

Jupyter Java kernels (**JJava** / **IJava**) provide **magics** for managing dependencies and **display helpers** for rendering rich HTML, Markdown, JSON, and images inside notebooks.

---

## 1. Line Magics & Cell Magics

### `%maven` — Load Artifacts from Maven Central
Add one or more `groupId:artifactId:version` coordinates in a cell before importing their classes:

```java
%maven com.google.code.gson:gson:2.11.0
%maven org.apache.commons:commons-math3:3.6.1

import com.google.gson.Gson;
import org.apache.commons.math3.stat.descriptive.DescriptiveStatistics;
```

Version ranges or multiple dependencies on separate `%maven` lines are supported, and transitive dependencies are automatically resolved and cached in your local Maven repository (`~/.m2/repository`).

### `%mavenRepo` — Register a Custom Repository
If an artifact is hosted outside Maven Central (for example JitPack or a company Nexus/Artifactory):

```java
%mavenRepo jitpack https://jitpack.io
%maven com.github.user:repo:tag
```

### `%%loadFromPOM` — Inline Maven POM Dependencies
Use the cell magic `%%loadFromPOM` when you want to paste a `<dependencies>` block (or a full POM snippet) directly from a library's README:

```xml
%%loadFromPOM
<dependencies>
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.17.2</version>
    </dependency>
</dependencies>
```

### `%jars` — Load Local JAR Files
Load local `.jar` files or glob patterns:

```java
%jars ./libs/my-helper.jar
%jars ./libs/*.jar
```

### `%classpath` — Add Directories or JARs to the Classpath
Useful when testing compiled `.class` files from a local build (`target/classes` or `build/classes/java/main`):

```java
%classpath ./target/classes
```

---

## 2. Rich Display (`display` and `render`)

The kernel exposes built-in helper methods in the notebook namespace:

### `display(Object data, String... mimeTypes)`
Renders content using Jupyter's rich MIME bundle system:

```java
// HTML table
display("""
    <table>
      <tr><th>Topic</th><th>Status</th></tr>
      <tr><td>Streams</td><td>Done</td></tr>
    </table>
    """, "text/html");

// Markdown
display("### Note\nJava **Records** generate `equals`, `hashCode`, and `toString`.", "text/markdown");
```

### `render(Object value)`
Converts a Java object into its registered MIME representations (for example `BufferedImage` -> PNG image in the cell output):

```java
import java.awt.*;
import java.awt.image.BufferedImage;

var img = new BufferedImage(240, 80, BufferedImage.TYPE_INT_RGB);
Graphics2D g = img.createGraphics();
g.setColor(new Color(30, 136, 229));
g.fillRect(0, 0, 240, 80);
g.setColor(Color.WHITE);
g.setFont(new Font("SansSerif", Font.BOLD, 20));
g.drawString("Java + Jupyter", 35, 48);
g.dispose();

render(img);
```

---

## 3. Useful Kernel / JShell Patterns

- **Inspecting variables & classes:** You can print collections cleanly using `String.join`, `Arrays.toString(...)`, or `System.out.printf(...)`.
- **Resetting state:** Use Jupyter's **Restart Kernel** button whenever you want to clear all `%maven` dependencies or reset conflicting variable/class definitions.
- **Avoid blocking stdin:** `Scanner(System.in)` works in Jupyter if the frontend supports `input_request`, but prefer passing test values directly in code cells so notebooks remain reproducible when run top-to-bottom.
