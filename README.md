# k3k - k3s in Kubernetes

This is a Helm chart to deploy k3s controlplanes to Kubernetes clusters.

## Features

- Loadbalancer with fixed IP
- Persistent Volume for k3s data (Kubeconfig, Certificates, etc)
- Agent-less Mode: controlplane "Nodes" (Pods in our case) do not run workloads and don't count as "Node" in the Cluster
- Fully compliant with Cilium + Longhorn

## Install

```
helm install k3k oci://cargo.ayedo.cloud/helm/k3k
```