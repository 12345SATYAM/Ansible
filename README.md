# BrightEdge DevOps Engineering Candidate Assignment

## Data Sync Kubernetes Deployment

This repository contains a production-oriented Kubernetes deployment for the
`data-sync` FastAPI microservice.
The solution covers:

1. **Task 1 — Kubernetes / Helm Deployment**
2. **Task 2 — Ansible Role for VM-based Deployment**
3. **Task 3 — Production Architecture and Design**

The implementation focuses on production readiness, reliability, observability,
security, scalability, maintainability, and operational simplicity.
```text
.
├── README.md
├── DESIGN.md
│
├── helm/
│   └── charts/
│       └── data-sync/
│           ├── Chart.yaml
│           ├── README.md
│           ├── values.yaml
│           ├── values.staging.yaml
│           ├── values.production.yaml
│           │
│           └── templates/
│               ├── _helpers.tpl
│               ├── configmap.yaml
│               ├── deployment.yaml
│               ├── hpa.yaml
│               ├── pdb.yaml
│               ├── secret.yaml
│               ├── service.yaml
│               └── servicemonitor.yaml
│
├── standard/
│   └── datasync/
│       ├── base.yaml
│       └── production/
│           ├── kustomization.yaml
│           └── deployment-patch.yaml
│
├── roles/
│   └── be-data-sync/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── data-sync.service.j2
│
├── playbooks/
│   └── playbook-data-sync.yml
│
└── group_vars/
    └── service.yml
```

Task 1: Helm and Kubernetes Deployment
```text
Kubernetes Resources

The Helm chart creates:

Deployment
Service
HorizontalPodAutoscaler
ConfigMap
Secret
PodDisruptionBudget
ServiceMonitor
Deployment

The Deployment supports:

Configurable replica count
Configurable container image
Configurable image pull policy
CPU/memory requests and limits
Security context
Liveness probe
Readiness probe
Rolling updates
Secret checksum-based rollout
Optional topology spread constraints

**Helm Validation**
#validate helm chat
helm lint helm/charts/data-sync

Render the default configuration:
helm template data-sync helm/charts/data-sync

Render staging:
helm template data-sync \
  helm/charts/data-sync \
  -f helm/charts/data-sync/values.yaml \
  -f helm/charts/data-sync/values.staging.yaml

Render production:
helm template data-sync \
  helm/charts/data-sync \
  -f helm/charts/data-sync/values.yaml \
  -f helm/charts/data-sync/values.production.yaml    

The rendered Kubernetes resources can be inspected using:

helm template data-sync helm/charts/data-sync > rendered.yaml

grep '^kind:' rendered.yaml

Expected resources output include:

PodDisruptionBudget
ConfigMap
Secret
Service
Deployment
HorizontalPodAutoscaler
ServiceMonitor

#check for checksum
helm template data-sync . \
  -f values.yaml \
  -f values.production.yaml > rendered-production.yaml

grep -A8 -B5 "checksum/secret" rendered-production.yaml

The production Kustomize overlay is located at:
standard/datasync/production/

It consumes the Helm-rendered base and applies production-specific configuration.
The overlay adds a topology spread constraint:

topologyKey: topology.kubernetes.io/zone
with:
maxSkew: 1
and:
whenUnsatisfiable: DoNotSchedule

This helps distribute data-sync replicas across GCP zones.
The production overlay also supports the secret checksum annotation so that changes
to the Secret can trigger a controlled Deployment rollout.

Validate the Kustomize configuration with:

kubectl kustomize standard/datasync/production
or:
kubectl kustomize standard/datasync/production > rendered-kustomize.yaml

#generate the Kustomize base:
got to root /Ansible

helm template data-sync helm/charts/data-sync \
  -f helm/charts/data-sync/values.yaml \
  -f helm/charts/data-sync/values.production.yaml \
  > standard/datasync/production/base.yaml

#final production manifest should include all seven required Kubernetes resources plus the checksum annotation and topology spread constraint
cd standard/datasync/production
kubectl kustomize . > rendered-kustomize.yaml  
```

Task 2: Ansible Role
```text
The role is: roles/be-data-sync/
Environment-specific variables are stored in: group_vars/service.yml

The role uses:
data_sync_app_env
data_sync_redis_host
data_sync_log_level

The systemd unit receives these values as environment variables:
APP_ENV
REDIS_HOST
LOG_LEVEL
Systemd Service

The service runs using the Python virtual environment:
/srv/data-sync/venv/bin/python

The service is configured with:
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true

The service starts automatically after system boot using:
WantedBy=multi-user.target
Ansible Handler

Configuration changes notify the:
Restart data-sync
handler.

The handler performs:
systemd daemon-reload
        ↓
restart be-data-sync

This ensures systemd configuration changes are applied without requiring a manual
restart.

Ansible Tags

The role supports:
install
deploy

For example:

ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--list-tasks --tags install

and:

ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--list-tasks --tags deploy
Ansible Validation

Run linting:
ansible-lint .

Expected result:
Passed: 0 failure(s), 0 warning(s)

Run syntax validation:
ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--syntax-check

List all tasks:
ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--list-tasks
```

Task 3 — Production Design
```text
The production architecture and design decisions are documented separately in: ARCHITECTURE.md and DESIGN.md

The design covers:
Scaling the service from approximately 2,000 requests/sec bursts while reducing
scale-out latency to less than 20 seconds.
Workload isolation from ClickHouse and other noisy neighbours on GKE.
Zero-downtime Redis password rotation.
```
