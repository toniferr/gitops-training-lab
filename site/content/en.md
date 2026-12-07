# Training 01 — GitOps and Flux foundations

<!--
Content of this training's website. Conventions (see site/README.md):
- Each "## Title {label}" is a section (one screen in presentation mode).
- "> [!NOTE]", "> [!TIP]", "> [!WARNING]" are callouts.
- "> [!DOCS]" with a list of links: further reading, at the foot of the section.
- ```flow, ```cards, ```steps and ```row blocks: one item per line, "Title | text".
- ```compare block: two lines, "Title | point | point…"; the first is what is in, the second what is left out.
- "repo:path" links point to the file on GitHub, on the published branch.
-->

```flow
Introduction | What we'll cover today, and what we won't.
Context | Where GitOps fits in our platform.
Theory | Clusters, manifests, reconciliation and GitOps in CI/CD.
Demo | GitOps with kind: a commit, a drift and a rollback.
```

## What this talk is (and isn't) about {Scope}

How software gets to run, **not the software itself**.

```compare
Today | Kubernetes | Configuration as code (CaC) | CD with GitOps and Flux | Platform architecture
Not today | Docker | Infrastructure as code (IaC) | CI | AI or programming languages | User interfaces or hardware
```

## Introduction {Context}

- **Where:** IOPEDGE architecture
- **What we provide:** a *locations* system where other teams deploy their workloads

![Platform: the locations system spans the ITX microservices, Azure in Europe, Asia and America (Cosmos DB, Event Hubs, Kubernetes…) and the EDGE store and warehouse clusters, with their current state; Inditex teams release their versions with a push to Git and Flux reconciles those clusters automatically](diagrams/iopedge-platform.en.svg "Each team releases on its own: it pushes to Git and Flux reconciles automatically. That's what we'll see today, on a small scale, in a lab.")

## What is a Kubernetes cluster? {Theory}

A **cluster** is a group of machines, called **nodes**, that work as if they were one.\
[Kubernetes](https://kubernetes.io/docs/concepts/overview/) coordinates them: you say *what* to run; it decides *where* and keeps it running.

![Kubernetes cluster: a control plane with kube-apiserver, etcd, scheduler and controller-manager, and two worker nodes with kubelet, containerd and Pods](diagrams/cluster.en.svg "A Pod is one or more containers that run together: the smallest unit in Kubernetes.")

> [!DOCS]
> - [Kubernetes: cluster components](https://kubernetes.io/docs/concepts/overview/components/)
> - [Kubernetes: Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
> - [Kind cluster tour](repo:docs/en/reference/kind-cluster-tour.md)
> - [Kind](https://kind.sigs.k8s.io/)

## Anatomy of a manifest {Theory}

A manifest is **configuration as code (CaC)**: who I am, what I want, what is happening.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-java-gitops  # k8s/deployment.yaml in java-api-gitops (trimmed)
spec:                    # what Git edits
  replicas: 2
  template:
    spec:
      containers:
        - name: java-api
          image: gitops-lab/java-api:0.1.0
status:                  # not in Git: the cluster writes it
  availableReplicas: 2
```

```cards
apiVersion + kind | The kind of contract with Kubernetes.
metadata | Name, labels, namespace.
spec | State **desired** by the team — what Git edits.
status | State **observed** — the cluster writes it and you read it with `kubectl`.
```

> [!DOCS]
> - [Kubernetes: `spec` and `status`](https://kubernetes.io/docs/concepts/overview/working-with-objects/#object-spec-and-status)
> - [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
> - [Kubernetes concepts](repo:docs/en/reference/kubernetes-concepts.md)

## Kubernetes reconciles state {Theory}

The basis of **GitOps**: **the same pattern**, with Git as the input.\
**Flux** is the tool for doing GitOps on Kubernetes.

![Kubernetes cluster with two ways into the kube-apiserver: you request a change, or Flux requests it from the desired state it reads from Git](diagrams/reconcile.en.svg "The controller-manager keeps comparing desired and actual state, and acts when they differ.")

> [!DOCS]
> - [Kubernetes concepts](repo:docs/en/reference/kubernetes-concepts.md)
> - [Kubernetes: controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
> - [Kubernetes: objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/)

## How GitOps fits into CI/CD {Theory}

Git becomes the input the cluster obeys, following [OpenGitOps](https://opengitops.dev/).

![The five layers, top to bottom: 1, code (CI); 2, image, with docker build (CI); 3, registry, with docker push (CI); 4, GitOps, where Flux pulls the manifests from the code (CD); 5, Kubernetes, which the controllers bring up (CD), and the kubelet pulls the image from the registry](diagrams/gitops-pipeline-simple.en.svg)

```row
Declarative | Desired state, not steps.
Versioned and immutable | Lives in Git, with history.
Pulled automatically | An agent in the cluster pulls it.
Continuously reconciled | Corrects drift every interval.
```

> [!DOCS]
> - [OpenGitOps principles](https://opengitops.dev/)
> - [Flux: core concepts](https://fluxcd.io/flux/concepts/)

## DEMO: GitOps with Kind {Our scenario}

We'll use a [**kind**](https://kind.sigs.k8s.io/) cluster (Kubernetes in Docker, inside WSL2), [**Flux**](https://fluxcd.io/flux/) installed in it and two repos on **GitHub**.

![Git, Flux and Kubernetes: you push to GitHub; cac-gitops-platform tells Flux which repositories to watch; source-controller pulls both; kustomize-controller applies the manifests to kube-apiserver; Kubernetes runs the java-api Deployment, Pods and Service](diagrams/gitops-flux.en.svg)

```row
cac-gitops-platform | What runs in the cluster: Flux, namespaces and watched apps.
java-api-gitops | The app: code, `Dockerfile` and manifests.
```

> [!DOCS]
> - [`GitRepository`](https://fluxcd.io/flux/components/source/gitrepositories/)
> - [`Kustomization`](https://fluxcd.io/flux/components/kustomize/kustomizations/)
> - [Flux architecture](repo:docs/en/reference/flux-architecture.md)
> - [`cac-gitops-platform`, file by file](repo:references/en/cac-gitops-platform.md)
> - [`java-api-gitops`, file by file](repo:references/en/java-api-gitops.md)

## Demo 1 — A commit becomes cluster state {Live demo}

```steps
Edit | In `k8s/deployment.yaml`, change `replicas: 2` → `1`.
Commit + push | To the `training/01-gitops-flux-foundations` branch.
Reconcile | Ask Flux to re-read Git and apply now, without waiting for the interval.
Verify | The Deployment goes to `1/1`.
```

```bash
git add k8s/deployment.yaml
git commit -m "scale java-api to 1 replica"
git push

flux reconcile kustomization java-api -n flux-system --with-source
kubectl rollout status deployment/api-java-gitops -n java-api
```

> [!DOCS]
> - [`flux reconcile`](https://fluxcd.io/flux/cmd/flux_reconcile/)
> - [`kubectl rollout`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)
> - [Learner guide](repo:training/01-gitops-flux-foundations/learner-guide.md)

## Demo 2 — Cause drift and watch it self-correct {Live demo}

A manual change in the cluster **is not** desired state.

```bash
kubectl scale deployment/api-java-gitops -n java-api --replicas=3
kubectl get deployment/api-java-gitops -n java-api   # 3/3, briefly

flux reconcile kustomization java-api -n flux-system --with-source
kubectl get deployment/api-java-gitops -n java-api   # back to 1/1
```

Kubernetes obeys the `scale` instantly because it doesn't know Git says `1`. On the next reconciliation, Flux compares Git with the cluster and undoes the manual change.

> [!TIP]
> It isn't magic: it is `kubectl apply` re-applied to an object that drifted from its YAML.

> [!DOCS]
> - [Why drift correction works](repo:docs/en/reference/flux-architecture.md#why-drift-correction-works)
> - [`kubectl scale`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/)

## Demo 3 — Rollback through Git {Live demo}

Going back is **another commit**, not a manual change in the cluster.

```bash
git revert HEAD --no-edit
git push

flux reconcile kustomization java-api -n flux-system --with-source
kubectl get deployment/api-java-gitops -n java-api   # back to 2/2
```

Flux reconciles the reverted state like any other commit, and the history of what happened stays intact.

> [!WARNING]
> Avoid `kubectl rollout undo`: it changes the cluster without changing Git, and Flux undoes it on the next cycle. Also avoid a manual `kubectl apply` against `java-api`: Flux already manages it, and doing it by hand blurs the source of truth.

> [!DOCS]
> - [`git revert`](https://git-scm.com/docs/git-revert)
> - [Flux: `prune`](https://fluxcd.io/flux/components/kustomize/kustomizations/#prune)

## How you use GitOps day to day {Day to day}

![The five layers, top to bottom: 1, the code (pom.xml, src/, Dockerfile and k8s/ in java-api-gitops); 2, docker build creates an OCI image in two stages, a Maven build stage and a JRE 21 runtime stage; 3, docker push publishes it to a registry such as Docker Hub, GHCR or Amazon ECR; 4, the YAML in Git pins the tag and Flux, with source-controller and kustomize-controller, applies it to kube-apiserver; 5, Kubernetes creates the Deployment, its ReplicaSet and two Pods, and the kubelet pulls the image from the registry](diagrams/gitops-pipeline.en.svg)

## Practise on your own {If you've caught the bug}

Repeat the whole exercise on **your own forks**: follow [Getting started](repo:README.md#getting-started) in the README, with a step-by-step guide and a quick start.

```cards
Fork | [`cac-gitops-platform`](https://github.com/toniferr/cac-gitops-platform) and [`java-api-gitops`](https://github.com/toniferr/java-api-gitops) into your account, unticking "Copy the `main` branch only".
Branch | `training/01-gitops-flux-foundations` in both forks.
Environment | [WSL2/Ubuntu setup](repo:docs/en/01-wsl-ubuntu-setup.md) and a `kind` cluster.
```

> [!DOCS]
> - [Kind: quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
> - [Post-bootstrap tour](repo:docs/en/reference/post-bootstrap-tour.md)
> - [Troubleshooting recipe](repo:docs/en/reference/kubectl-cheatsheet.md#troubleshooting-recipe)
