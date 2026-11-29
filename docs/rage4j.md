---
type: Technology
title: Rage4J
description: "A Java library that scores what your LLM app answers and fails the test when a score drops below your limit."
resource: https://rage4j.dev/
tags: [java, llm, rag, testing, llm-evaluation, hallucinations, tool-calling, ci]
generated: { by: claude/sonnet-5.5, at: 2026-11-29T13:20:40Z }
sources:
  - { resource: https://github.com/explore-de/rage4j, id: docs, title: "Rage4J README, docs and source, MIT; API names only, no prose copied" }
  - { resource: https://rage4j.dev/, title: "Rage4J documentation site, built from the MIT repository" }
  - { resource: https://github.com/explore-de/rage4j/blob/main/docusaurus/docs/rage4j-core/metrics/tool_call_accuracy.md, id: tools, title: "Rage4J tool call accuracy documentation, MIT, facts only" }
  - { resource: https://repo1.maven.org/maven2/dev/rage4j/rage4j-assert/2.0.2/, id: pom, title: "Maven Central rage4j-assert 2.0.2 POM, MIT project; coordinates only" }
---

`assertEquals` does not work on LLM answers, because the wording changes between runs. Rage4J scores the meaning: a second model (the judge) checks the claims, or embeddings measure how close two texts are. The name stands for RAG Evaluations for Java, where RAG means answering from documents your app retrieves.[^docs]

# When it is useful

- You changed a prompt, model or retriever and need to know whether the answers got worse.
- Your document chatbot sometimes states things that are not in the documents it retrieved.
- Your agent must call the right tool with the right arguments, and no other tool.
- Test data must not go to a cloud provider, so the judge has to be a local Ollama model.

**Where it beats the alternatives**

- Python tools such as Ragas or DeepEval: the checks stay in your Java tests and build.
- Writing your own judge prompts: faithfulness, correctness, relevance and similarity scores come ready made.
- Tool checks can point at the Java method (`OrderTools::refund`) and are compared in code, without a judge model.[^tools]
- Limits: judged scores vary between runs and cost model calls, so leave a margin in your limits. It needs Java 21 and LangChain4j, and no edge over other Java evaluation libraries is claimed here.

# Examples

Does the answer stick to the documents? Judged by a local model:

```java
RageAssert rage = new OllamaLLMBuilder()
        .withChatModel("llama3.2")             // no API key
        .build();

rage.given()
        .question("Can I return an opened item?")
        .context("Opened items can be returned within 14 days.") // what was retrieved
        .when()
        .answer(assistant::chat)               // your app: String -> String
        .then()
        .assertFaithfulness(0.8);              // share of claims backed by the context
```

Did the agent do the right thing?

```java
rage.given()
        .question("Refund order A-17")
        .expectedToolCall(OrderTools::refund)  // a LangChain4j @Tool method
        .withArgument("orderId", "A-17")
        .when()
        .answerFrom(agent::chat)               // returns Result<String>
        .then()
        .assertToolCallAccuracy(1.0)
        .then()
        .assertNoUnexpectedToolCalls();
```

Dependencies: `dev.rage4j:rage4j-assert:2.0.2` (test scope), plus `langchain4j` and `langchain4j-ollama` or `langchain4j-open-ai`, which you add yourself.[^pom]

[Rage4J](https://rage4j.dev/)

[^docs]: Rage4J documentation and README, MIT.
[^tools]: Rage4J tool call accuracy documentation, MIT.
[^pom]: rage4j-assert 2.0.2 POM on Maven Central.
