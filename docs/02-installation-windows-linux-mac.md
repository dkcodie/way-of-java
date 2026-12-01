# Installation Guide (Windows, macOS, Linux)

This guide walks through installing a JDK, JupyterLab, and a Java kernel (**JJava** or **IJava**), plus configuring **VS Code**.

---

## Step 1: Install JDK (17 or 21 LTS)

Install a modern LTS JDK (Eclipse Temurin / Adoptium recommended):
- **Windows (winget):**
  ```powershell
  winget install EclipseAdoptium.Temurin.21.JDK
  ```
- **macOS (Homebrew):**
  ```bash
  brew install --cask temurin@21
  ```
- **Ubuntu/Debian:**
  ```bash
  sudo apt update && sudo apt install -y openjdk-21-jdk
  ```

Verify Java is on your `PATH`:
```bash
java -version
javac -version
jshell --version
```

Make sure `JAVA_HOME` points to the JDK root (not `/bin`).

---

## Step 2: Install Python & JupyterLab

Create a clean virtual environment (recommended) or install in your Python environment:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install --upgrade pip jupyterlab notebook ipykernel
```

Verify Jupyter works:
```bash
jupyter --version
```

---

## Step 3: Install a Java Kernel

### Option A: JJava (Recommended for JDK 17 / 21+)

1. Download the latest `jjava-<version>-kernelspec.zip` release from the `dflib/jjava` GitHub Releases page.
2. Extract it to a folder (for example `jjava-kernel/`).
3. Install the kernelspec into Jupyter:
   ```bash
   jupyter kernelspec install path/to/jjava-kernel --user --name=java
   ```
   *(If you extracted an archive containing a `java/` directory with `kernel.json`, point `jupyter kernelspec install` directly at the directory that contains `kernel.json`.)*

### Option B: IJava (Classic Kernel)

1. Download `ijava-<version>.zip` from `SpencerPark/IJava` releases.
2. Unzip it into a temporary directory.
3. Run the bundled installer script:
   ```bash
   python install.py --user
   ```
   *(Or `--sys-prefix` if installing inside an activated `.venv`.)*

---

## Step 4: Verify the Kernel

Run:
```bash
jupyter kernelspec list
```

You should see `java` listed alongside `python3`, e.g.:
```text
Available kernels:
  java       C:\Users\<you>\AppData\Roaming\jupyter\kernels\java
  python3    ...
```

Inspect `kernel.json` inside that folder to confirm it launches `java` with the kernel `.jar`.

---

## Step 5: Running Notebooks

### In JupyterLab (Browser)
```bash
jupyter lab
```
Open any `.ipynb` file under `courses/` and select the **Java** kernel if prompted.

### In VS Code
1. Install the **Extension Pack for Java** and the **Jupyter** extension (`ms-toolsai.jupyter`).
2. Open any `.ipynb` file in `courses/`.
3. Click **Select Kernel** (top right) -> **Jupyter Kernel...** -> **Java**.
   - If VS Code does not list `Java`, check that your selected Python/Jupyter environment in VS Code matches the environment where `jupyter kernelspec list` shows `java`, or place the kernelspec in your user Jupyter directory (`--user`).
