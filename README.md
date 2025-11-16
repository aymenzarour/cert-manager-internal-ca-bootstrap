# Internal CA lab for Kubernetes cluster

Overview

This repository contains an Ansible playbook and a small role that configures an internal Certificate Authority (CA) for your Kubernetes cluster using cert-manager resources.

Goal

We will configure cert-manager resources to act as a cluster CA. The workflow implemented in the `internal_ca` role is:

1. Create a self-signed `ClusterIssuer` (temporary signer).
2. Request a root `Certificate` signed by the self-signed issuer and store it in a Kubernetes Secret (`cluster-root-ca-secret`) in the `cert-manager` namespace.
3. Wait for the Secret containing the CA certificate to be present and ready.
4. Create a final `ClusterIssuer` that uses the root CA stored in the Secret. This issuer becomes the cluster's trust root for issuing other certificates.

Files changed / important files

- `playbook.yaml` - top-level playbook that applies the `internal_ca` role on `localhost`.
- `roles/internal_ca/tasks/main.yaml` - the role tasks that create the self-signed issuer, the root Certificate, wait for the secret, and create the final issuer. All comments in this file have been translated to English for clarity.
- `inventory/hosts` - simple local inventory used by the playbook.

Prerequisites

- Ansible installed (for running the playbook).
- The `kubernetes.core` Ansible collection available (the play uses `kubernetes.core.k8s` and `kubernetes.core.k8s_info`). Install with:

  ansible-galaxy collection install kubernetes.core

- A Kubernetes cluster reachable from the machine running Ansible and `kubectl` configured (the play targets `localhost` and uses the configured kubeconfig).
- cert-manager installed in the cluster (the tasks create `Certificate` and `ClusterIssuer` resources).

How it works (summary)

- The role first creates a self-signed `ClusterIssuer` named `cluster-ca-selfsigned`.
- Then it creates a `Certificate` resource named `cluster-root-ca` in namespace `cert-manager` with `isCA: true` and `secretName: cluster-root-ca-secret`. cert-manager will create the Secret with the generated CA key/cert.
- The role waits for the Secret to appear and contain `tls.crt`.
- Finally it creates `cluster-internal-issuer` (a `ClusterIssuer` of type `ca`) that references the `cluster-root-ca-secret`. This issuer can then be used to issue certificates for cluster services.

Usage

Run the playbook locally:

```bash
ansible-playbook -i inventory/hosts playbook.yaml
```

Notes and assumptions

- This repository focuses on illustrating the CA bootstrap flow with cert-manager. It does not manage cert-manager installation itself.
- Secrets and keys are created in-cluster as Kubernetes Secrets. Secure your cluster and Secrets appropriately for production use.
- The role is intentionally minimal and assumes cert-manager is functioning correctly to sign and store certificates.

Next steps / improvements

- Add idempotent checks and better error handling around cert-manager readiness.
- Optionally create Kubernetes `Issuer` resources in specific namespaces if you want per-namespace issuers.
- Add unit or integration tests to validate the created resources.

Contact

If you want changes in the structure or additional documentation (e.g., a diagram or sample workflows), tell me what you'd like and I will add it.
