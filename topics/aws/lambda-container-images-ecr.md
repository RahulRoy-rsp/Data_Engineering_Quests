# How do Lambda container images differ from ZIP deployments, and how are images published?

## Interview-ready answer

AWS Lambda can deploy code as a ZIP archive or a container image. A ZIP is convenient for a small function using a supported runtime; an image packages the runtime environment and dependencies and can suit native libraries or an existing container build process. For example, build a Linux image for the function's architecture, push it to Amazon Elastic Container Registry (ECR), and deploy its image digest to Lambda. Images offer packaging control but require base-image patching and Lambda runtime compatibility; they are not unrestricted long-running containers.

## Detailed explanation

A **container image** is a layered, versioned package containing application files and dependencies. A **registry** stores images; ECR is AWS's container registry. A **runtime** executes code, and a Lambda handler processes each invocation. A ZIP deployment supplies an archive and uses a Lambda runtime or an appropriately configured custom runtime; an image supplies its own runtime environment. Check current size limits and runtime support instead of assuming they are the same. An existing Lambda function's package type cannot be changed between ZIP and image; create a new function and plan traffic migration.

### Build and publish an illustrative function

1. Start with an AWS Lambda language base image, add a handler and locked dependencies, and configure the handler as directed by the language-specific image documentation. AWS language base images include the runtime interface client. With an OS-only or non-AWS image, include a compatible runtime interface client or otherwise implement the Lambda Runtime API.
2. Build a Linux image for **one** architecture matching the Lambda function, not a multi-architecture manifest. The image must run with a read-only root filesystem, expose required files to Lambda's default user, and use `/tmp` for temporary writes. The local runtime emulator helps exercise the handler but does not reproduce all managed-service behavior.
3. Test and scan the image, authenticate a deployment identity to ECR, and push a tagged image to a private ECR repository in the **same AWS Region** as the function. Record its immutable image digest. A deployer needs only the relevant build/push and deployment permissions; image retrieval has separate Lambda/ECR permissions, especially across accounts.
4. Create or update the image-based function using the intended digest and wait for it to become active. Lambda resolves an image reference during deployment; merely moving a tag later does not automatically deploy the new image. Retain referenced images and repository permissions: Lambda may need to retrieve them again. Exercise an invocation and check logs and metrics.

As a concrete example, a comparison function might need a database driver with native libraries. Build and test an image containing the driver and handler; push version A, deploy its digest, and invoke it with synthetic table names. If version B fixes a dependency, rebuild, scan, push, explicitly update Lambda to B, and verify before shifting production traffic. Do not place passwords in image layers or build arguments.

Docker builds reuse **layers**, which improves repeated builds but can leave old dependencies cached. Pin base-image digests and dependencies for reproducibility, then intentionally update, rebuild, scan, and redeploy to receive fixes. A multi-stage build can keep compilers out of the final image; smaller images reduce transfer and attack surface, though image size alone does not predict runtime performance. Pinning without an update process preserves old vulnerabilities.

### Practice: the database client works locally but is missing in Lambda

First check that the function points to the intended image digest. Inspect that image, not your workstation: was the executable copied into the final build stage? Is it on the runtime `PATH` (the directories searched for commands), executable by Lambda's default user, and built for the right architecture with its shared libraries present? Test by invoking the same image with synthetic input. The local emulator can catch packaging mistakes but cannot verify the deployed function's database access.

If the client starts, distinguish its result from the invocation result. A tool that documents `0 = match`, `1 = differences`, and `2 = error` has completed the comparison at status 1. Return a clear application result such as `differences` rather than treating it as a failed invocation. A timeout or an executable that never starts is not a comparison result. Keep credentials out of arguments and diagnostics. For a scan that cannot reliably finish within Lambda's limits, split it into bounded work against a consistent snapshot or choose a longer-running job; packaging it as an image does not extend the timeout.

**Key takeaway:** ECR stores the artifact, Lambda executes it, and the application reports whether the comparison matched, differed, or failed.

## Further reading

- [Bash arguments and exit status](../automation/bash-arguments-exit-status.md) — interpreting the comparison tool's documented return codes.

- [AWS Lambda container image requirements](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) — runtime interface, architecture, filesystem, ECR, and deployment constraints.
- [Lambda Python container deployment](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) — a complete build, ECR push, deployment, and digest-resolution example.
- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) — layers, pinned base images, and multi-stage builds.
