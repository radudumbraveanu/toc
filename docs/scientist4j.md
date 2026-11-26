---
type: Technology
title: Scientist4J
description: "A Java library that runs your old and new code side by side, returns the old result, and records where the new one differs."
resource: https://github.com/rawls238/Scientist4J
tags: [java, refactoring, legacy-code, testing-in-production, safe-migration, behavior-comparison]
generated: { by: claude/sonnet-5.5, at: 2026-11-26T13:39:27Z }
sources:
  - { resource: https://github.com/rawls238/Scientist4J, id: repo, title: "Scientist4J README and source, MIT, facts only" }
  - { resource: https://repo1.maven.org/maven2/com/github/rawls238/Scientist4JCore/1.0/, id: maven, title: "Maven Central release 1.0 (POM and sources), MIT project, facts only" }
---

Tests check the inputs you thought of. Here the rewrite faces real production inputs while callers still get the trusted answer. It is a Java port of GitHub's Ruby library Scientist. The project says it is no longer actively maintained.[^repo]

# When it is useful

- You are rewriting a risky calculation (pricing, permissions, search ranking) and tests do not convince you it behaves the same.
- Legacy code has undocumented edge cases, and only real traffic will reveal them.
- You replaced a query or data source and need to compare both results and timings before switching.
- Not for code with side effects (writes, emails, payments): both versions really run.

**Where it beats the alternatives**

- Hand-written `if` and compare: you get random run order, caught candidate exceptions, timers and mismatch counters (Micrometer or Dropwizard) ready made.
- Feature flag rollout: users never receive the new result while you are still checking it.
- Unit tests: they cannot invent your production data. This adds to them, it does not replace them.

# Examples

```java
class PriceExperiment extends Experiment<BigDecimal> {
    PriceExperiment(MeterRegistry registry) {
        super("price", new MicrometerMetricsProvider(registry));
    }

    @Override protected boolean enabled() {          // sample 5% of calls
        return ThreadLocalRandom.current().nextInt(100) < 5;
    }

    @Override protected boolean isAsyncCandidateOnly() {
        return true;                                 // new code runs off the caller thread
    }

    @Override protected boolean compareResults(BigDecimal old, BigDecimal fresh) {
        return old.compareTo(fresh) == 0;            // 1.0 matches 1.00
    }

    @Override protected void publish(Result<BigDecimal> r) {
        if (r.getMatch().equals(Optional.of(false))) {
            log.warn("price mismatch, old = {}", r.getControl().getValue());
        }
    }
}

// create once and reuse: each instance owns a 2-thread pool
BigDecimal price = experiment.run(
        () -> oldPrice(order),     // control: returned to the caller
        () -> newPrice(order));    // candidate: only compared
```

Dependency: `com.github.rawls238:Scientist4JCore:1.0`, plus `micrometer-core` (optional, add it yourself).[^maven] Without overriding `publish`, mismatches only show up as counters.

[Scientist4J](https://github.com/rawls238/Scientist4J)

[^repo]: Scientist4J README, MIT.
[^maven]: Scientist4JCore 1.0 on Maven Central.
