---
type: Technology
title: JBang
description: A launcher that runs a single Java file (or a JAR from Maven) directly, downloading the JDK and the dependencies it declares inline.
resource: https://www.jbang.dev/
tags: [java, scripting, cli, no-build-file, quick-prototype, jdk-install]
generated: { by: claude/sonnet-5.5, at: 2026-11-04T11:00:00Z }
sources:
  - { resource: https://www.jbang.dev/, id: site, title: "JBang home page, MIT project" }
  - { resource: https://github.com/jbangdev/jbang, id: repo, title: "JBang README, MIT" }
  - { resource: https://www.jbang.dev/documentation/jbang/latest/dependencies.html, id: deps, title: "JBang dependencies docs, MIT project" }
---

Java scripts without a project: no `pom.xml`, no build folder. Put `//DEPS` comments at the top of a `.java` file and run it like a shell script.

# When it is useful

- You need a quick script or one-off tool and Java is the language you know best, but a Maven or Gradle project is too much ceremony.
- You want to share a runnable Java example or a bug reproduction as one file that works on a machine with no JDK.
- You want to run a Java CLI from Maven Central without installing it by hand.
- You want to turn a script into a command on your PATH, or publish your tools so others run them by name.

**Where it beats the alternatives**

- Plain `java File.java`: it fetches dependencies and the JDK for you; the built-in launcher does neither.
- Maven or Gradle project: one file, dependencies in comments, nothing to scaffold. For a real multi-module app, a build tool is still the better tool.
- Python or shell scripts: you keep Java's typing and libraries, at the cost of a first-run download and compile.

# Examples

A script with a dependency (`hello.java`):[^deps]

```java
//DEPS com.google.guava:guava:33.0.0-jre
import com.google.common.base.Strings;

public class hello {
    public static void main(String[] args) {
        System.out.println(Strings.repeat("=", 10));
    }
}
```

```bash
jbang hello.java
```

Install it, scaffold a CLI script, or run a published artifact:[^repo]

```bash
curl -Ls https://sh.jbang.dev | bash -s - app setup
jbang init --template=cli hello.java
jbang com.github.lalyos:jfiglet:0.0.9 "Hello JBang!"
```

[JBang](https://www.jbang.dev/)

[^deps]: Script is original; the `//DEPS` syntax follows the JBang dependencies docs, MIT.
[^repo]: Commands from the JBang README and docs, MIT.
