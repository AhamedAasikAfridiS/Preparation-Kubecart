# KubeCart CI/CD and GitHub Actions Reference

## Scope

This document focuses on the implemented **CI/CD delivery path** for KubeCart, with emphasis on:

- GitHub Actions
- Docker image build and tagging
- Trivy scan-before-push
- GHCR publishing
- ArgoCD GitOps deployment
- ArgoCD Image Updater write-back flow

It is written for presentations, technical interviews, panel discussions, and diagram generation.

---

## 1. CI Pipeline Breakdown

### Repository model

KubeCart follows a **multi-repo microservices** model.

Each microservice repository contains a thin GitHub Actions workflow that calls a shared reusable workflow stored in the `shared-workflow` repository.

Operational benefit:

- one reusable CI standard
- consistent pipeline behavior across all services
- less duplicated workflow code

### Workflow trigger model

The service-level workflow is triggered by:

- `push` to `dev`
- `pull_request` targeting `dev`
- `pull_request` targeting `main`
- `workflow_dispatch`

This means the pipeline supports both continuous development validation and controlled production-oriented validation paths.

### Branch strategy

KubeCart uses branch context to differentiate delivery behavior:

- **`dev` path**
  - aligned to the development environment
  - favors fast iteration and commit-level traceability
- **`main` path**
  - aligned to the production delivery path
  - favors release-style version control

### Shared workflow job structure

At a delivery level, the reusable workflow is organized into these stages:

```text
Setup / Build
  -> Security Gates
  -> Docker Build
  -> Trivy Image Scan
  -> Docker Push
  -> GitOps Handoff
```

### What each stage does

**Setup / Build**

- checks out source code
- installs Node.js dependencies
- runs a build only if the repository exposes a build script

**Security gates**

- the shared workflow separates quality/security validation before container publishing
- the critical image-security gate for deployment is the Trivy stage before push

**Docker build**

- logs in to GHCR
- resolves the image repository name from the GitHub repository
- calculates the image tag based on branch context
- checks whether that image tag already exists in GHCR
- builds only when the tag does not already exist

**Trivy scan**

- scans the built image before it is pushed
- evaluates `HIGH` and `CRITICAL` vulnerabilities

**Docker push**

- pushes only after the image build and Trivy scan succeed
- skips pushing when the target image already exists

### Practical implementation pattern

The workflow avoids rebuilding the same image multiple times:

- image is built once
- exported as `image.tar`
- uploaded as an artifact
- reused by the scan stage
- reused again by the push stage

This is a strong CI design choice because it keeps the scanned artifact identical to the pushed artifact.

---

## 2. Docker Workflow

### Image naming

The workflow derives the image repository as:

```text
ghcr.io/<github-owner>/<repository-name>
```

This creates a clean per-repository image model in GHCR.

### Tagging strategy

**Dev**

- uses the full Git commit SHA as the image tag
- provides exact traceability from deployed image back to source commit

**Production path**

- uses release-style semantic version tagging behavior
- aligns production delivery with controlled version progression

### Build control

Before building, the workflow checks whether the image already exists in GHCR.

If the image already exists:

- the build is skipped
- the push is skipped
- the image can still be referenced by downstream logic

This prevents redundant registry writes and unnecessary rebuilds.

### Build implementation details

The pipeline uses Docker Buildx and GitHub Actions cache integration:

- `cache-from: type=gha`
- `cache-to: type=gha,mode=max`

Why this matters:

- improves rebuild speed
- reduces repeated layer work
- makes multi-service CI more efficient

### Push control

The push job is gated by all of the following:

- Docker build success
- Trivy scan success
- image does not already exist

This makes the registry publish step explicitly post-scan and policy-aware.

---

## 3. Security Integration

### Trivy before push

KubeCart places **Trivy image scanning before registry push**, not after deployment.

That means:

- the image is evaluated before it becomes a candidate artifact for GitOps deployment
- vulnerability gating happens early in the artifact lifecycle

### Vulnerability policy

Trivy is configured to scan for:

- `HIGH`
- `CRITICAL`

### Dev versus production-path behavior

**Dev**

- Trivy is strict
- detected `HIGH` or `CRITICAL` issues fail the scan stage
- failed scan blocks the image push

**Production path**

- Trivy still runs
- scan result is non-blocking at this stage
- image flow remains observable without enforcing the same strict gate as dev

### Why this is a good interview talking point

- It shows security is integrated into CI, not treated as an afterthought.
- It demonstrates different enforcement behavior for development and production delivery paths.
- It proves the registry is protected by a pre-push security checkpoint.

---

## 4. CD Pipeline (GitOps Flow)

### Separation of CI and CD

KubeCart deliberately separates artifact creation from deployment.

**CI responsibilities**

- build image
- scan image
- publish image to GHCR

**CD responsibilities**

- track desired deployment state in Git
- update image tags in Helm values
- reconcile changes into Kubernetes

This is a classic GitOps separation of concerns.

### ArgoCD integration

Two ArgoCD Applications represent the two environments:

- `kubecart-dev`
- `kubecart-prod`

Each Application points to:

- the Helm chart repository
- a branch
- an environment-specific values file
- a Kubernetes namespace

### Image Updater flow

ArgoCD Image Updater watches the image repositories declared in the Application annotations.

For each environment, it:

1. detects a new acceptable image tag in GHCR
2. updates the matching image tag field in the correct Helm values file
3. commits that change back to Git

### Helm values write-back mechanism

The write-back targets are:

- `values-dev.yaml` for development
- `values-prod.yaml` for production

This is important because deployment changes are not pushed directly into the cluster.

Instead:

- Git is updated first
- ArgoCD then reconciles Git to cluster

### Update policy by environment

**Development**

- branch: `dev`
- values file: `values-dev.yaml`
- image strategy: newest-build style tracking
- allowed tags: commit-SHA pattern
- ArgoCD sync: automated with prune and self-heal

**Production**

- branch: `main`
- values file: `values-prod.yaml`
- image strategy: semver-style tracking
- allowed tags: semantic version pattern
- ArgoCD sync: controlled, without the same automated sync behavior as dev

### Why this matters architecturally

- Dev moves quickly with automatic reconciliation.
- Prod remains declarative but introduces a release-control layer.
- CI never needs direct Kubernetes credentials to perform deployment.

---

## 5. Complete Flow Diagram (Textual)

### CI flow

```text
Developer pushes code / opens PR
  -> Service repository GitHub Actions workflow starts
  -> Workflow calls shared reusable CI template
  -> Checkout source
  -> Install dependencies
  -> Run build when build script exists
  -> Resolve branch context (dev or main path)
  -> Resolve image name in GHCR
  -> Generate image tag
  -> Check whether image already exists
  -> Build Docker image if needed
  -> Save image as artifact
  -> Run Trivy scan on built image
  -> If scan policy passes, push image to GHCR
```

### GitOps CD flow

```text
New image available in GHCR
  -> ArgoCD Image Updater detects new valid tag
  -> Image Updater edits Helm values file in Git
  -> Commit is written to the Helm chart repository
  -> ArgoCD notices Git change
  -> ArgoCD renders Helm chart with updated values
  -> ArgoCD syncs desired state to Kubernetes
  -> Updated Pods are rolled out in target namespace
```

### End-to-end platform flow

```text
Source code change
  -> GitHub Actions CI
  -> Docker image build
  -> Trivy pre-push scan
  -> GHCR image publish
  -> ArgoCD Image Updater write-back to Helm values
  -> ArgoCD sync
  -> Kubernetes rollout
  -> Traffic served through HAProxy and kgateway
```

---

## 6. Key Talking Points

### Panel discussion points

- KubeCart uses a **multi-repo CI standardization model** by delegating service pipelines to a reusable GitHub Actions workflow.
- The pipeline is designed so that the **image scanned is the same image pushed**, because the built image is saved and reused across stages.
- Security is enforced **before registry publication**, which is stronger than scanning only after deployment.
- GitOps keeps CI and cluster access decoupled. CI produces artifacts; ArgoCD performs reconciliation from Git.
- Environment behavior is intentionally different:
  - dev emphasizes speed, auto-sync, and commit-level traceability
  - production emphasizes controlled versioning and tighter deployment control

### Interview justification points

- **Why reusable workflows?**
  - To avoid duplicating CI logic across every microservice repository.

- **Why GHCR?**
  - It fits naturally with GitHub Actions and per-repository image publishing.

- **Why SHA tags in dev?**
  - They map a deployed image directly to a unique source commit.

- **Why semantic version style in production?**
  - It supports predictable release management and clearer change communication.

- **Why GitOps?**
  - It makes deployment state auditable, reviewable, and reproducible through Git.

- **Why auto-sync only in dev?**
  - Development benefits from fast feedback loops, while production benefits from an extra control point.

---

## 7. Common Questions and Answers

### Why GitOps over traditional CD?

GitOps keeps the desired deployment state in Git rather than pushing runtime changes directly from CI. In KubeCart, that means ArgoCD becomes the reconciler, Git becomes the source of truth, and deployment changes are auditable and reproducible.

### How do image updates propagate to the cluster?

The CI pipeline publishes a new image to GHCR. ArgoCD Image Updater detects the new valid tag, writes that tag into the correct Helm values file, commits the change to Git, and ArgoCD then syncs that updated Git state into Kubernetes.

### What ensures an image is not pushed before security validation?

The Docker push job depends on the Trivy stage. The image is built first, scanned second, and pushed only after the scan stage succeeds under the configured branch policy.

### Why use different image tag strategies for dev and production?

Dev uses commit-level traceability for rapid iteration and debugging. Production uses release-oriented versioning so deployments are easier to reason about, promote, and communicate.

### How do you handle rollback in this model?

Rollback is handled through Git and Helm values. You can revert the image tag change in the environment values file or move the values file back to a previously known-good tag, then let ArgoCD reconcile that state into the cluster.

### Why keep Helm values in a separate GitOps repository?

It separates build concerns from deployment-state concerns. Service repositories focus on producing images, while the Helm repository defines what should run in each environment.

### How is production controlled differently from development?

Development is configured for automated reconciliation with self-heal and prune. Production is still Git-driven, but it does not use the same automatic sync posture, which introduces a deliberate operational control point.

---

## Presentation Summary

KubeCart implements a reusable GitHub Actions CI model across multiple service repositories, publishes versioned images to GHCR, enforces Trivy scanning before push, and uses ArgoCD Image Updater plus ArgoCD to complete a GitOps deployment loop. The result is a clean separation between build and deploy, faster automation in dev, and more controlled delivery in the production path.
