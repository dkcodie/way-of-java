# Troubleshooting & JVM Flags

## 1. Customizing `kernel.json`

Run `jupyter kernelspec list` to locate your `java` kernel directory, then open `kernel.json`. A typical `kernel.json` looks like:

```json
{
  "argv": [
    "java",
    "-Xmx1024m",
    "--add-opens", "java.base/jdk.internal.misc=ALL-UNNAMED",
    "-jar",
    "{connection_file_or_kernel_jar_path}",
    "{connection_file}"
  ],
  "display_name": "Java",
  "language": "java",
  "interrupt_mode": "message"
}
```

*(Keep the exact `-jar` path and `{connection_file}` placeholder that your installer created; only add/adjust JVM flags before `-jar`.)*

### Useful JVM Flags to Add Before `-jar`
- **Increase heap size** for larger datasets: `"-Xmx2g"`
- **Enable preview language features** (if experimenting with preview JDK features): `"--enable-preview"` (also configure JShell compiler options if supported by your kernel)
- **UTF-8 encoding on Windows**: `"-Dfile.encoding=UTF-8"`

---

## 2. Common Issues & Fixes

### Issue: `InaccessibleObjectException` or `IllegalAccessError` on JDK 16+
Older IJava releases or reflection-heavy libraries may fail on JDK 17/21 due to strong encapsulation of JDK internals.

**Fix:**
1. Prefer **JJava**, which handles modern JDK module flags cleanly.
2. Or add the required `--add-opens` flags to `kernel.json` before `-jar`:
   ```json
   "--add-opens", "java.base/jdk.internal.misc=ALL-UNNAMED",
   "--add-opens", "java.base/java.lang=ALL-UNNAMED",
   "--add-opens", "java.base/java.util=ALL-UNNAMED"
   ```

### Issue: `java` Not Found When Launching Kernel
**Symptom:** Jupyter fails to start the kernel with `FileNotFoundError` / `CreateProcess` error.

**Fix:**
- Ensure `java` is on the system `PATH`, **or** replace `"java"` in `kernel.json` with the full path to `java.exe` (use forward slashes or escaped backslashes in JSON):
  ```json
  "C:/Program Files/Eclipse Adoptium/jdk-21/bin/java.exe"
  ```

### Issue: `%maven` Fails Behind Corporate Proxy or Offline
**Symptom:** Dependency resolution hangs or fails with connection/SSL errors.

**Fix:**
- Configure proxy settings in `~/.m2/settings.xml`, or pass `-Dhttp.proxyHost=... -Dhttp.proxyPort=...` / `-Dhttps.proxyHost=... -Dhttps.proxyPort=...` in `kernel.json`.
- For offline usage, download the `.jar` locally and load it via `%jars path/to/file.jar`.

### Issue: VS Code Does Not Show the Java Kernel
**Fix:**
1. Verify `jupyter kernelspec list` in your terminal actually prints `java`.
2. Install the kernelspec with `--user` so it sits in `%APPDATA%\jupyter\kernels\java` (Windows) or `~/.local/share/jupyter/kernels/java` (Linux) / `~/Library/Jupyter/kernels/java` (macOS).
3. Reload the VS Code window (`Ctrl+Shift+P` -> `Developer: Reload Window`) and re-open **Select Kernel**.

### Issue: Variable Type Cannot Be Changed Across Cells
In Java (unlike Python), variables are statically typed, though JShell allows *redeclaring* a variable with the same name and a new type in a separate top-level statement (`int x = 1;` then `String x = "hi";`). If you run into stale state or broken class references after editing a class, click **Restart Kernel** and run cells from the top.
