# Data Sync Platform Architecture

## 1. Overview

The `data-sync` service is deployed in two supported environments:

- Kubernetes/GKE using Helm and Kustomize
- GCP VM infrastructure using Ansible

The Kubernetes deployment is designed for scalable, observable and highly
available workloads. The Ansible role provides an equivalent deployment model
for services running directly on GCP VMs.

The repository separates application deployment configuration from environment
specific configuration to make deployments predictable and maintainable.

---

## 2. High-Level Architecture

```text
                         +----------------------+
                         |      Git Repository  |
                         +----------+-----------+
                                    |
                  +-----------------+----------------+
                  |                                  |
                  v                                  v
          Kubernetes / GKE                    GCP VM / Ansible
                  |                                  |
          +-------+--------+                  +------+------+
          |                |                  |             |
       Helm Chart      Kustomize          Ansible Role   systemd
          |                |                  |             |
          +-------+--------+                  +------+------+
                  |                                  |
                  v                                  v
          +---------------+                    data-sync
          | data-sync Pods|
          +-------+-------+
                  |
          +-------+--------+
          |                |
          v                v
        Redis          Prometheus
                         |
                      Grafana
                         |
                       Loki