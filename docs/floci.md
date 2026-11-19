---
type: Technology
title: Floci
description: "A free, MIT-licensed local AWS emulator: one container (or native binary) that answers AWS API calls on port 4566, with no AWS account or auth token."
resource: https://github.com/floci-io/floci
tags: [aws, local-development, testing, localstack-alternative, ci, docker]
generated: { by: claude/sonnet-5.5, at: 2026-11-04T10:00:00Z }
sources:
  - { resource: https://github.com/floci-io/floci, id: repo, title: "Floci README, MIT" }
  - { resource: https://floci.io/floci/, id: docs, title: "Floci docs, MIT project" }
---

Point the AWS SDK, CLI, Terraform or CDK at `http://localhost:4566` and your code talks to a fake AWS on your machine. It covers a long list of services, from S3, SQS and DynamoDB to Lambda, Cognito and RDS.

# When it is useful

- Your integration tests need S3, SQS, DynamoDB or similar, and you do not want to hit real AWS from CI.
- You want to try Terraform, OpenTofu or CDK changes locally before they touch a real account.
- Your LocalStack setup now wants an auth token or a paid tier, and you need a drop-in replacement (the project claims you swap the image).
- You want a throwaway AWS in a Java, Node, Python or .NET test, started by a Testcontainers module.

**Where it beats the alternatives**

- LocalStack Community: by the project's own claim, no auth token, MIT license, and a much smaller and faster container. These are self-reported, so check before you rely on them.
- Real AWS dev account: free, offline, and nothing to clean up or get billed for.
- Many services are in-process stubs (for example Bedrock Runtime returns dummy replies), so it does not beat real AWS on fidelity.

# Example

Start it:[^repo]

```yaml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
```

Use it from the AWS CLI:[^docs]

```bash
docker compose up -d
aws --endpoint-url http://localhost:4566 s3 mb s3://my-bucket
```

Any non-empty credentials work (for example `test`/`test`) and any region.

[Floci on GitHub](https://github.com/floci-io/floci)

[^repo]: Compose snippet from the Floci README, MIT.
[^docs]: Command from the Floci docs quick start, MIT.
