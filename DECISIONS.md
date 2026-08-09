# Data-Sync Production Design

## 1. Scaling Strategy

The current CPU-based HPA is reactive. At approximately 2,000 requests/sec, waiting for
metrics collection, HPA evaluation, pod scheduling, image pulling, and application startup
creates ~90 second scale-out delay.

I would use a combination of **pre-warming, faster HPA scaling, and request-based metrics**.

### Proposed approach

```text
                    Traffic
                       |
                       v
              +----------------------+
              | Load Balancer/Ingress|
              +-------+--------------+
                      |
                      v
              +---------------+
              | data-sync     |
              | Kubernetes    |
              | Service       |
              +-------+-------+
                      |
          +-----------+-----------+
          |           |           |
        Pod 1       Pod 2       Pod N
          ^           ^           ^
          |           |           |
       HPA/KEDA based on traffic metrics

CPU alone is not an ideal scaling signal for an API service. I would expose/request metrics
such as:
Requests per second
Request queue depth
Request latency (p95/p99)
Active requests
CPU and memory utilization
Redis connection count
Redis latency
Pod startup time    

a. Transition to KEDA (Kubernetes Event-driven Autoscaling)
Replaces default CPU-based HPA with proactive event-driven autoscaling using custom metrics:
via Prometheus metrics `http_requests_in_flight` or ingress `requests_per_second`.
Configure KEDA polling interval to `5s` (`pollingInterval: 5`).
b. Utilize GKE Image Streaming or DaemonSet-based image pre-pulling to reduce image pull time to < 2s.
c. Optimize Readiness Probes: Set initial delay to `2s`, period to `2s`, and failure threshold to `2` to register new pods within 5–6 seconds of startup.
d. KEDA Cron Scaler: Pre-scale the deployment baseline prior to known daily peak traffic hours.
e. Tune HPA to evaluate more frequently and use aggressive scale-up behavior while
keeping scale-down conservative.

Trade-off:
a. Over-provisioning (Pause Pods) --> ~10–15% baseline compute cost overhead.
b. KEDA Fast Polling (5s) | Cuts metric evaluation lag | Increased API server/Prometheus scrape load.
```


## 2. Workload isolation

To eliminate CPU starvation and unpredictable latency caused by co-located ClickHouse analytics pods, I will enforce physical and logical separation using Kubernetes scheduling primitives.

```text
GKE Cluster
|
+-- General Node Pool
|     |
|     +-- normal workloads
|
+-- Data-Sync Node Pool
      |
      +-- data-sync pods

a. Use Compute-optimized machine family (e.g., `c2` or `c3` instances) configured with GKE Autoscaler.

b. Taints and Tolerations
    Ensure general workloads or analytics tasks are strictly forbidden from running on `data-sync` compute nodes/pods.
    - Node Taint: `workload=data-sync:NoSchedule`
    - Pod Toleration:
    ```yaml
    tolerations:
    - key: "workload"
        operator: "Equal"
        value: "data-sync"
        effect: "NoSchedule"      

c. Node Affinity: Direct data-sync pods specifically to their dedicated node pool:
    affinity:
    nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
            - key: workload
            operator: In
            values:
            - data-sync     

d. Priority Classes & Resource Quotas
PriorityClass: Assign data-sync a high-priority PriorityClass (e.g., value: 1000000) so it preempts lower-priority tasks if emergency capacity is restricted.

Guaranteed QoS Class: Set requests equal to limits for CPU and Memory on data-sync containers. This prevents CPU throttling and ensures the Linux kernel places pods in the non-compressible cgroups tier.            
```

## 3. Zero-Downtime Redis Secret Rotation

I would avoid manually updating the Secret and restarting all pods simultaneously. I will implement a Dual-Authentication Transition Pattern. Ideally, Redis authentication would temporarily support both old and new credentials during the rotation window.
```text
[ Phase 1: Dual-Auth Enabled ] ──► [ Phase 2: Rolling Deployment ] ──► [ Phase 3: Final Clean-up ]
 (Redis accepts Pass A & B)          (Pods update to Pass B)           (Revoke Pass A in Redis)

The rotation flow would be:

Secret Manager
      |
      v
Kubernetes Secret
      |
      v
Rolling Deployment
      |
      +--> Pod 1 --> new password
      +--> Pod 2 --> old password
      +--> Pod 3 --> old password
      |
      +--> Pod 4 --> new password

The Deployment would use a rolling strategy with:
maxUnavailable: 0
controlled maxSurge
readiness probes
PodDisruptionBudget      

Before rotating Redis credentials, I would ensure the application can gracefully reconnect
to Redis when authentication changes. I would monitor Redis authentication failures,
connection errors, request error rate, and p95/p99 latency during the rollout.

I would verify that:

New pods authenticate successfully using the new credential.
Existing pods continue serving traffic during the rollout.
Redis authentication failures remain within the expected baseline.
All replicas eventually run with the new credential.
Application health and latency remain within SLO.
```
