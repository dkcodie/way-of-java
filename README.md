# Way of Java — Jupyter Java Kernel Docs & Courses

A complete, structured learning repository for running **Java interactively in Jupyter Notebooks** (JupyterLab & VS Code) alongside a progressive Java course from fundamentals to modern concurrency and external Maven libraries.

## Repository Structure

```text
way-of-java/
├── README.md
├── docs/
│   ├── 01-overview-and-kernels.md
│   ├── 02-installation-windows-linux-mac.md
│   ├── 03-magics-and-dependencies.md
│   └── 04-troubleshooting-and-jvm-flags.md
├── cheatsheets/
│   └── java-jupyter-cheatsheet.md
└── courses/
    ├── 01-java-basics/
    │   ├── 01-hello-jupyter-and-jshell.ipynb
    │   └── 02-variables-types-and-control-flow.ipynb
    ├── 02-oop-and-modern-java/
    │   ├── 01-classes-records-and-encapsulation.ipynb
    │   └── 02-inheritance-polymorphism-and-interfaces.ipynb
    ├── 03-collections-generics-and-streams/
    │   ├── 01-collections-and-generics.ipynb
    │   └── 02-lambdas-optional-and-streams.ipynb
    ├── 04-exceptions-io-and-concurrency/
    │   ├── 01-exceptions-and-nio-files.ipynb
    │   └── 02-concurrency-and-virtual-threads.ipynb
    └── 05-jupyter-maven-and-data/
        └── 01-maven-dependencies-and-rich-display.ipynb
```

## Recommended Setup (Quick Start)

1. **Install JDK 17 or JDK 21 (LTS)** and ensure `JAVA_HOME` and `PATH` are configured.
2. **Install JupyterLab** (or use VS Code with the Jupyter extension):
   ```bash
   pip install jupyterlab
   ```
3. **Install a Jupyter Java Kernel** (see [docs/02-installation-windows-linux-mac.md](docs/02-installation-windows-linux-mac.md)):
   - **JJava** (recommended for JDK 17–21+) or **IJava** (classic JShell kernel).
4. **Verify your kernel** and launch JupyterLab:
   ```bash
   jupyter kernelspec list
   jupyter lab
   ```

## Learning Path

1. Read [docs/01-overview-and-kernels.md](docs/01-overview-and-kernels.md) and [docs/03-magics-and-dependencies.md](docs/03-magics-and-dependencies.md).
2. Work through `courses/01-java-basics/` through `courses/05-jupyter-maven-and-data/` in order.
3. Keep [cheatsheets/java-jupyter-cheatsheet.md](cheatsheets/java-jupyter-cheatsheet.md) open as a quick reference.
