---
type: Technology
title: Apache Ossie
description: A vendor-neutral YAML/JSON format for writing down what your data means (tables, joins, metrics, synonyms), so different data and AI tools can share it.
resource: https://ossie.apache.org/
tags: [semantic-layer, interoperability, metric-drift, ai-agents, text-to-sql, bi, vendor-lock-in, dbt, yaml, apache]
generated: { by: claude/sonnet-5.5, at: 2026-11-29T14:32:00Z }
sources:
  - { resource: https://github.com/apache/ossie/blob/main/README.md, id: readme, title: "Apache Ossie README, Apache-2.0" }
  - { resource: https://github.com/apache/ossie/blob/main/core-spec/spec.md, id: spec, title: "Ossie core specification, Apache-2.0" }
  - { resource: https://github.com/apache/ossie-converters/blob/main/README.md, id: converters, title: "ossie-converters README, Apache-2.0" }
  - { resource: https://github.com/apache/ossie-converters/blob/main/dbt/README.md, id: dbt, title: "ossie-converters dbt converter README, Apache-2.0" }
  - { resource: https://ossie.apache.org/, id: home, title: "Apache Ossie home page, Apache-2.0" }
---

Such a description is called a semantic model, and each tool usually keeps its own. With Ossie you define "revenue" once and convert it to and from tools such as dbt, Snowflake, Databricks or Cube. It was formerly called Open Semantic Interchange (OSI).[^readme]

**Early days:** it is in the Apache Incubator[^home] and spec 0.3.0.dev0 is a draft that can still change in breaking ways.[^spec]

# When it is useful

- The same metric shows different numbers in two dashboards, because each tool has its own definition.
- You are adding or replacing a BI tool or semantic layer and do not want to retype metrics, joins and descriptions by hand.
- Your AI agent writes SQL and must know which join to use, and that "turnover" means revenue.
- You are building a data tool and need to import customers' semantic models without writing an importer for every vendor.

**Where it beats the alternatives**

- Versus a converter for every pair of tools: each tool needs to convert only to and from one common format.[^converters]
- Versus keeping the model in one vendor's format: the core is neutral, and vendor-only settings travel in a separate `nonportable_extensions` section.[^spec]
- Limits: it is a format, not a query engine (the query interfaces are drafts),[^readme] and conversion can lose things. dbt conversion-funnel metrics, for example, are dropped.[^dbt] With only one tool, it has no edge yet.

# Examples

One metric, with the words people use for it:[^spec]

```yaml
version: 0.3.0.dev0
name: shop
datasets:
  - name: orders
    source: shop.public.orders
    fields:
      - name: amount
        expression:
          sql: amount
        datatype: Decimal
metrics:
  - name: revenue
    expression:
      sql: SUM(orders.amount)
    description: Money from all orders, before refunds
    ai_context:
      synonyms: ["sales", "turnover"]
```

Turn an existing dbt semantic layer into Ossie. The converter is run from source:[^dbt]

```bash
git clone --recurse-submodules https://github.com/apache/ossie-converters.git
cd ossie-converters/dbt

# semantic_manifest.json is produced by `dbt parse` in your dbt project
uv run ossie-dbt msi-to-ossie \
  -i ~/my-project/target/semantic_manifest.json -o shop.yaml
```

[Apache Ossie](https://ossie.apache.org/) · [Converters](https://github.com/apache/ossie-converters)

[^readme]: Apache Ossie README. Facts only, rephrased. Apache-2.0.
[^home]: Apache Ossie home page. Facts only, rephrased. Apache-2.0.
[^spec]: Ossie core specification. Key names from the spec; example written for this card. Apache-2.0.
[^converters]: ossie-converters README. Facts only, rephrased. Apache-2.0.
[^dbt]: dbt converter README. Command name and flags from the README. Apache-2.0.
