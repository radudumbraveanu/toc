---
type: Technology
title: PIT (Pitest)
description: "A mutation testing tool for Java: it plants small bugs in your compiled code and checks whether your tests notice."
resource: https://pitest.org/
tags: [java, testing, mutation-testing, test-quality, weak-assertions, ci]
generated: { by: claude/sonnet-5.5, at: 2026-11-04T12:00:00Z }
sources:
  - { resource: https://pitest.org/, id: site, title: "PIT home and Maven quickstart, site CC BY-NC-SA 3.0, facts only" }
  - { resource: https://github.com/hcoles/pitest, id: repo, title: "PIT repository, Apache-2.0" }
  - { resource: https://loiane.com/2026/06/mutation-testing-java-pit/, id: loiane, title: "Loiane Groner blog post, facts only" }
  - { resource: https://salivity.github.io/java/article/mutation-testing-in-java-with-pit, id: salivity, title: "salivity overview article, facts only" }
  - { resource: https://javapro.io/2026/01/21/test-your-tests-mutation-testing-in-java-with-pit/, id: javapro, title: "JAVAPRO article, facts only" }
---

Line coverage only proves a line ran, not that a test would fail if it were wrong. PIT changes `>` to `>=`, `+` to `-`, a return value to `null`, then reruns the tests. A test that still passes means a bug could slip through.

# When it is useful

- Coverage says 90%+ but you do not trust the tests, for example tests that run code with weak or no assertions.
- You suspect a boundary check (`<` vs `<=`) is untested and want PIT to point at the exact line.
- You want a quality gate on tests in CI that is harder to game than a coverage percentage.
- You are reviewing a legacy module and want to know which tests are worth keeping.

**Where it beats the alternatives**

- Line/branch coverage (JaCoCo): coverage tells you what ran; PIT tells you what is actually checked. They work together, PIT does not replace coverage.
- Other JVM mutation tools: PIT is the one with active Maven and Gradle plugins and a ready HTML report. No claim of a technical edge beyond that.
- Cost: it reruns tests many times, so a fast suite becomes slow. Scope it to a few packages and run it nightly or locally, not on every build.

# Examples

A test that PIT flags:

```java
boolean isAdult(int age) { return age >= 18; }

@Test void adultsAreAdults() {
    assertTrue(isAdult(30));
    assertFalse(isAdult(5));
}
```

PIT changes `>=` to `>`, the tests still pass, and the mutant survives. Add `assertTrue(isAdult(18))` and it dies.

Run it from Maven (JUnit 5 needs its plugin added, otherwise PIT finds no tests):[^site]

```xml
<plugin>
  <groupId>org.pitest</groupId>
  <artifactId>pitest-maven</artifactId>
  <version>1.30.1</version>
  <dependencies>
    <dependency>
      <groupId>org.pitest</groupId>
      <artifactId>pitest-junit5-plugin</artifactId>
      <version>1.2.3</version>
    </dependency>
  </dependencies>
</plugin>
```

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

The HTML report goes to `target/pit-reports`.

[PIT](https://pitest.org/)

[^site]: Plugin coordinates and goal name as documented by PIT (code Apache-2.0, site CC BY-NC-SA 3.0); the surrounding block is written by the author. The JUnit 5 plugin requirement also appears in the Loiane and JAVAPRO articles.
