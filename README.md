# AI SRE: LLM-Based Kubernetes Pod Diagnosis and Remediation

An automated troubleshooting tool that detects common Kubernetes pod failures, uses an LLM to diagnose the root cause, proposes a safe fix, and applies it only after human approval.

## Problem

When a pod fails in Kubernetes (image pull errors, out-of-memory kills, missing configuration), engineers manually run `kubectl get pods`, `kubectl logs`, and `kubectl describe pod`, then interpret the output to figure out a fix. This is repetitive and slows down incident response, especially for common, well-known failure patterns.

## What this does

1. Detects a failing pod in the cluster
2. Collects logs and events via `kubectl`
3. Sends that data to an LLM (Groq API, Llama 3.3 70B) for root-cause diagnosis
4. Parses a structured response into a fix type and value
5. Builds the exact `kubectl` command needed to resolve it
6. Asks for human approval before applying anything
7. Falls back to pattern-matching rules if the LLM response is unusable

No fix is ever applied automatically without a human saying yes.

## Architecture

Pod fails (ImagePullBackOff, OOMKilled, etc.)
|
v
Python script collects logs + events (kubectl)
|
v
LLM API diagnoses root cause (Groq / Llama 3.3)
|
v
Proposed fix (image, env var, or memory limit)
|
v
Human approval (yes / no)
|
v
Fix applied via kubectl


## Tech stack

- **Kubernetes**: k3s (lightweight distribution, runs on a 1-vCPU / 1GB RAM instance)
- **Language**: Python 3
- **LLM**: Groq API (Llama 3.3 70B) — cloud inference, no local GPU/RAM required
- **Tooling**: kubectl, subprocess, requests

## Supported failure types

| Failure | Detected via | Fix applied |
|---|---|---|
| `ImagePullBackOff` | Pod events | Updates container image |
| `OOMKilled` | Pod events / exit code 137 | Raises memory limit |
| Missing env var | Application logs | Sets required environment variable |

## Setup

```bash
curl -sfL https://get.k3s.io | sh -

mkdir -p ~/.kube
sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config

python3 -m venv venv
source venv/bin/activate
pip install requests

export GROQ_API_KEY="your-key-here"
```

## Usage

```bash
kubectl apply -f broken-image.yaml
python3 ai_sre.py
```

Example output:

POD STATUS
NAME READY STATUS RESTARTS AGE
broken-app-d85c85897-9zm7f 0/1 ImagePullBackOff 0 4m40s

AI SRE ANALYSIS
ISSUE: The pod cannot start due to an image pull error.
ROOT_CAUSE: The image "nginx:not-exist" does not exist in the registry.
FIX_TYPE: SET_IMAGE
FIX_VALUE: nginx:latest

Proposed Fix:
kubectl set image deployment/broken-app app=nginx:latest

Approve fix? (yes/no): yes
Applying fix...
deployment.apps/broken-app image updated


Two test scenarios are included:
- `broken-image.yaml` — simulates `ImagePullBackOff`
- `broken-memory.yaml` — simulates `OOMKilled` under a memory-constrained limit

## Design decisions

- **Lightweight Kubernetes (k3s) instead of full Minikube** — runs reliably on a free-tier-sized instance without needing 1.8GB+ of RAM just for the control plane.
- **Cloud LLM API instead of a locally-hosted model** — avoids the multi-GB RAM footprint of running a model like Gemma locally, while keeping inference fast and free-tier compatible.
- **Human-in-the-loop approval** — the tool never auto-executes a fix. This mirrors real SRE practice: automation should reduce toil, not remove human judgment from production changes.
- **Fallback logic** — if the LLM response can't be parsed into a valid fix, the script falls back to deterministic pattern matching on known error strings, so a single bad LLM response doesn't leave the tool with no answer.

## Limitations

- Covers only the failure types listed above; unusual or multi-cause failures still need a human
- Diagnosis quality depends on the LLM's response and the completeness of the logs/events collected
- Designed for a single-deployment, single-namespace demo; not yet built for multi-tenant or multi-cluster use

## Possible extensions

- Add more fix types (CPU limits, replica count, liveness/readiness probe tuning)
- Slack/webhook notification instead of interactive terminal approval
- Continuous watch mode instead of one-shot execution
- Metrics on time-to-diagnosis vs. manual triage
