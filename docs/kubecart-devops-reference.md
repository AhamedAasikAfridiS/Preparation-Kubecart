# KubeCart DevOps Reference

## Scope

This document covers the implemented DevOps and infrastructure design of **KubeCart**, an e-commerce microservices platform.

Scope boundaries:

- Focus is limited to Kubernetes, Helm, CI/CD handoff, GitOps delivery, and infrastructure-level design.
- Application business logic is intentionally excluded.
- Content is based on the implemented setup: **HAProxy, Kubernetes Gateway (`kgateway`), Kubernetes, Helm, GitHub Actions, GHCR, Trivy, ArgoCD, and ArgoCD Image Updater**.

---

## 1. Architecture Overview

### High-level request path

```text
Browser
  -> HAProxy
  -> Kubernetes Gateway (Gateway API, gatewayClassName: kgateway)
  -> Internal Kubernetes Services
  -> Microservice Pods
  -> Dedicated MongoDB StatefulSet per service
```

### End-to-end request flow

1. A client request starts at the browser.
2. **HAProxy** acts as the external entry point and forwards traffic into the Kubernetes environment.
3. Traffic reaches the **Kubernetes Gateway** implemented through Gateway API resources:
   - `Gateway`
   - `HTTPRoute`
4. The **HTTPRoute** matches the incoming path and forwards the request to the correct backend **ClusterIP Service**.
5. The Kubernetes Service load-balances traffic across the Pods of the target microservice.
6. The microservice processes the request and communicates with its own dedicated MongoDB instance through internal Kubernetes DNS and Service discovery.

### Routing model in KubeCart

The gateway is configured with path-based routing:

```text
/api/auth           -> auth-service
/api/products       -> product-service
/api/orders         -> order-service
/api/cart           -> cart-service
/api/profiles       -> user-profile-service
/api/notifications  -> notification-service
/                    -> frontend-service
```

### Role of each layer

**HAProxy**

- Serves as the edge entry point before traffic reaches the cluster.
- Acts as the first network hop from the browser into Kubernetes.

**Kubernetes Gateway (`kgateway`)**

- Provides in-cluster north-south traffic routing.
- Uses Gateway API resources instead of embedding routing logic inside each application.
- Centralizes external request routing at the platform layer.

**Microservices**

- Run as Kubernetes Deployments.
- Expose internal endpoints through ClusterIP Services.
- Communicate with each other through Kubernetes service discovery.

**Databases**

- Each service is backed by its own MongoDB instance.
- Databases run as StatefulSets because they need persistent storage and stable identity.

---

## 2. Kubernetes Concepts Used

### Pods

- Every workload ultimately runs inside Pods.
- Pods are the runtime unit for the frontend, backend services, and MongoDB containers.

### Deployments

Deployments are used for stateless workloads:

- `frontend`
- `auth-service`
- `cart-service`
- `product-service`
- `order-service`
- `notification-service`
- `user-profile-service`

Why Deployments are used here:

- They support replica-based horizontal scaling.
- They manage rolling updates for application Pods.
- They are appropriate for services whose state is externalized to MongoDB.

### StatefulSets

StatefulSets are used for MongoDB instances:

- `auth-mongo`
- `cart-mongo`
- `product-mongo`
- `order-mongo`
- `notification-mongo`
- `profile-mongo`

Why StatefulSets are used here:

- Databases require persistent volume claims.
- Each database instance needs a stable identity.
- Stateful workloads must preserve storage across Pod restarts or rescheduling.

### Services

**ClusterIP Services**

- Each application service is exposed internally with `type: ClusterIP`.
- These Services provide stable in-cluster endpoints for service-to-service communication.

Examples:

- `auth-service`
- `cart-service`
- `product-service`
- `order-service`
- `notification-service`
- `user-profile-service`
- `frontend-service`

**Headless Services**

- MongoDB uses headless Services with `clusterIP: None`.
- This is aligned with StatefulSet networking and stable service identity.

### Namespaces

Namespaces are used for environment separation:

- `dev`
- `prod`

Why this matters:

- Environment isolation is enforced at the Kubernetes resource level.
- The same chart can be deployed into different namespaces with different values files.
- Service DNS remains environment-scoped, for example:
  - `product-service.dev.svc.cluster.local`
  - `product-service.prod.svc.cluster.local`

### ConfigMaps and Secrets

Configuration is externalized from container images:

- **ConfigMaps** store non-sensitive runtime configuration.
- **Secrets** store sensitive values such as:
  - `MONGO_URI`
  - JWT secrets
  - SMTP credentials

Implementation pattern:

- Pods load configuration through `envFrom`.
- Each service receives:
  - one ConfigMap
  - one Secret

This keeps images reusable across environments while environment-specific data stays in Kubernetes manifests and Helm values.

### Probes

The Deployments define:

- **Readiness probes** to determine when a Pod can receive traffic.
- **Liveness probes** to detect unhealthy containers and restart them.

This improves rollout safety and service availability.

### Horizontal scaling

The frontend chart includes a **HorizontalPodAutoscaler (HPA)** with CPU-based scaling targets.

This shows a platform pattern where stateless workloads can scale independently from stateful data services.

### Inter-service communication

Services communicate over the internal cluster network using Kubernetes DNS and ClusterIP Services.

Examples from the implemented configuration:

- `cart-service` calls `product-service`
- `order-service` calls `product-service`
- `order-service` calls `notification-service`

This keeps east-west traffic private to the cluster.

---

## 3. Microservices Deployment Strategy

### Stateless versus stateful split

**Stateless workloads**

- Frontend and business services are deployed as Deployments.
- Their runtime state is not stored in the container filesystem.
- They can be rescheduled or scaled without data loss.

**Stateful workloads**

- MongoDB instances are deployed as StatefulSets.
- They rely on persistent storage through volume claim templates.
- They require stable storage mapping and predictable identity.

### Why each service has a separate database

KubeCart follows a database-per-service model.

Benefits in this implementation:

- Strong service ownership over data.
- Reduced coupling between services at the persistence layer.
- Independent lifecycle for each service database.
- Lower risk that a schema change in one service affects another service directly.
- Better alignment with microservice autonomy.

Operational implication:

- The platform has to manage multiple stateful components instead of a single shared database.
- This increases the number of StatefulSets and persistent volumes, but improves service boundary clarity.

### Why this strategy fits Kubernetes

- Stateless services are easy to scale and roll out using Deployments.
- Databases remain isolated and persistent through StatefulSets.
- The model is clear from an operations perspective: application traffic is routed through Services, while data persistence is managed independently per service.

---

## 4. Helm Architecture

### Umbrella chart concept

KubeCart uses an **umbrella Helm chart** named `kubecart`.

Purpose:

- Provide one deployment entry point for the whole platform.
- Coordinate related subcharts through a shared values structure.
- Standardize deployment for both `dev` and `prod`.

### Subcharts in the umbrella chart

The umbrella chart declares subcharts for:

- `frontend`
- `gateway`
- `auth-service`
- `cart-service`
- `product-service`
- `order-service`
- `notification-service`
- `user-profile-service`
- `mongodb`
- `storage`

This means platform infrastructure and workloads are packaged together in one release model.

### Global values pattern

Most runtime configuration lives under `.Values.global.*`.

Examples:

- `.Values.global.namespace`
- `.Values.global.frontend`
- `.Values.global.auth-service`
- `.Values.global.gateway`
- `.Values.global.mongodb`

Why this matters:

- Shared environment configuration stays centralized.
- Subcharts can read a common contract.
- Environment switching becomes mostly a values-file concern instead of a template rewrite.

### Image override pattern

The chart also keeps top-level image keys such as:

- `frontend.image.tag`
- `auth-service.image.tag`
- `cart-service.image.tag`

This is an important design detail.

Why it exists:

- Templates prefer service-specific top-level image values when present.
- They fall back to `.Values.global.<service>.image.*`.
- This lets **ArgoCD Image Updater** change only image tags in Helm values files without modifying the broader global configuration model.

### Environment-specific values

The chart uses:

- `values-dev.yaml`
- `values-prod.yaml`

These files define environment-specific differences such as:

- target namespace
- image pull policy
- replica counts
- service-to-service URLs
- image tags

### Practical outcome

With this Helm design:

- the chart structure stays stable
- the deployment contract stays centralized
- environment promotion is controlled through values files instead of duplicate manifests

---

## 5. CI/CD Flow End-to-End

### Delivery sequence

```text
Developer change
  -> GitHub Actions CI in each microservice repository
  -> Docker image build
  -> Trivy image scan before registry push
  -> Push image to GHCR
  -> ArgoCD Image Updater detects new image tag
  -> Image Updater commits updated tag into Helm values file
  -> ArgoCD reconciles Git state to Kubernetes
```

### What CI is responsible for

GitHub Actions handles:

- source checkout
- dependency installation
- application build when a build script exists
- container image build
- Trivy image scanning before push
- publishing images to GHCR

### What CD is responsible for

ArgoCD and ArgoCD Image Updater handle:

- monitoring image repositories
- updating Helm values in Git
- reconciling Git-defined desired state into Kubernetes

This creates a clean split:

- **CI builds artifacts**
- **GitOps CD deploys declared state**

### Environment mapping

- The **development delivery path** is tied to the `dev` branch and `values-dev.yaml`.
- The **production delivery path** is tied to the `main` branch and `values-prod.yaml`.

### Image tagging model

The implementation is designed around two update behaviors:

- **Dev**: commit-SHA style image tracking for rapid iteration
- **Prod**: semantic-version style image tracking for controlled release management

This supports traceability in development and release discipline in production.

---

## 6. GitOps with ArgoCD

### How ArgoCD is used in this setup

KubeCart uses ArgoCD as the deployment controller for Kubernetes.

Two ArgoCD Applications are defined:

- `kubecart-dev`
- `kubecart-prod`

Each Application points to:

- the Helm chart repository
- a Git branch
- an environment-specific values file
- a destination namespace in Kubernetes

### Dev application behavior

`kubecart-dev`:

- tracks the Helm repo `dev` branch
- uses `values-dev.yaml`
- deploys into the `dev` namespace
- has automated sync enabled
- enables:
  - prune
  - self-heal
  - namespace creation

Operational meaning:

- Dev continuously reconciles to the latest approved Git state.
- Drift is corrected automatically.

### Prod application behavior

`kubecart-prod`:

- tracks the Helm repo `main` branch
- uses `values-prod.yaml`
- deploys into the `prod` namespace
- keeps `CreateNamespace=true`
- does not enable auto-sync in the same way as dev

Operational meaning:

- Production changes remain Git-defined, but deployment is more controlled.
- This introduces an approval-style gate before production reconciliation.

### Role of ArgoCD Image Updater

ArgoCD Image Updater watches the container image repositories defined in ArgoCD Application annotations.

Its responsibilities in KubeCart:

- detect new image tags in GHCR
- update the correct Helm values file
- commit the new tag back to Git

Write-back targets:

- `values-dev.yaml` for dev
- `values-prod.yaml` for prod

### Declarative deployment model

This design is declarative because:

- Kubernetes desired state is stored in Git
- ArgoCD continuously compares Git state with cluster state
- deployment happens by reconciling manifests, not by pushing imperative `kubectl` commands from CI

That is the core GitOps principle in KubeCart.

---

## 7. Key Design Decisions

### Why GitOps

- Git becomes the source of truth for deployment state.
- Every deployment-relevant change is auditable in version control.
- Environment state is reproducible.
- ArgoCD continuously enforces the declared configuration.
- CI remains focused on artifact creation instead of direct cluster mutation.

### Why Helm

- The platform contains multiple related services and infrastructure components.
- An umbrella chart simplifies coordinated deployment.
- Shared values reduce duplication.
- Environment-specific overrides are easier to manage through values files than raw manifest copies.

### Why separate environments with namespaces

- `dev` and `prod` are isolated at the Kubernetes namespace boundary.
- The same chart can be reused with different values.
- Internal service DNS stays environment-specific.
- Operational risk is reduced because development and production resources are not mixed.

### Why a separate database per service

- Preserves clear service boundaries.
- Prevents one service from becoming tightly coupled to another service's schema.
- Matches a microservice-oriented ownership model.

### Why use SHA-oriented dev updates and version-oriented prod updates

- Dev benefits from fast traceability to a specific commit.
- Prod benefits from more intentional release labeling and promotion discipline.
- Different update strategies match different operational goals.

### Why scan before image push

- Vulnerability evaluation happens before the image is published as a deployable artifact.
- This reduces the chance of insecure images entering the release path.

---

## 8. Terminology

**HAProxy**

- An edge proxy/load balancer that receives external traffic before forwarding it into the Kubernetes platform.

**Gateway API**

- A Kubernetes API for defining traffic entry points and routing behavior using resources such as `Gateway` and `HTTPRoute`.

**Gateway**

- The resource that defines the listener and entry point into the cluster.

**HTTPRoute**

- The resource that maps URL paths to backend Services.

**Pod**

- The smallest deployable runtime unit in Kubernetes.

**Deployment**

- A Kubernetes controller used for stateless applications that need replica management and rolling updates.

**StatefulSet**

- A Kubernetes controller for workloads that require stable identity and persistent storage.

**ClusterIP Service**

- An internal-only Kubernetes Service used for east-west traffic within the cluster.

**Headless Service**

- A Service with `clusterIP: None`, commonly used with StatefulSets for stable networking.

**Namespace**

- A Kubernetes isolation boundary used here to separate `dev` and `prod`.

**ConfigMap**

- A Kubernetes object for non-sensitive configuration data.

**Secret**

- A Kubernetes object for sensitive configuration data.

**Readiness Probe**

- A health check that determines when a Pod is ready to receive traffic.

**Liveness Probe**

- A health check that determines whether a container should be restarted.

**HorizontalPodAutoscaler (HPA)**

- A Kubernetes controller that scales Pods based on resource metrics.

**Helm**

- A package manager for Kubernetes that templates and deploys application manifests.

**Umbrella Chart**

- A parent Helm chart that includes multiple dependent subcharts.

**Subchart**

- A Helm chart packaged as part of a larger umbrella chart.

**Values File**

- A YAML file used by Helm to inject environment-specific configuration into templates.

**GHCR**

- GitHub Container Registry, used here to store Docker images for all microservices.

**Commit SHA**

- A full Git commit identifier used for highly traceable dev image tagging.

**Semantic Version**

- A release version format used for structured production versioning.

**GitOps**

- An operating model where desired deployment state is stored in Git and reconciled into the cluster automatically.

**ArgoCD**

- A GitOps controller that syncs Kubernetes resources from Git repositories.

**ArgoCD Image Updater**

- A controller that watches container image repositories and writes updated image tags back into Git-managed manifests or Helm values.

---

## Study Summary

KubeCart implements a production-style DevOps flow centered on Kubernetes, Helm, and GitOps. Stateless services run as Deployments behind ClusterIP Services, while each service owns a dedicated MongoDB StatefulSet for persistence. HAProxy and `kgateway` handle ingress routing, Helm standardizes multi-service deployment, GitHub Actions builds and scans images, GHCR stores artifacts, and ArgoCD with Image Updater closes the loop by reconciling image-tag changes from Git into the cluster.
