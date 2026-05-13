## Description

This rule verifies the health of the Node Feature Discovery (NFD) operator on OpenShift clusters. NFD is a critical operator that discovers hardware features and capabilities on each node and labels them accordingly, setting the stage for workload scheduling and hardware-dependent functionality.

The rule checks two conditions:

1. The NFD operator has been installed via a Subscription (package name `nfd`)
2. All pods in the `openshift-nfd` namespace are Running with all containers ready

## Prerequisites

- Access to the OpenShift cluster with permissions to list operator subscriptions and pods
- The `oc` command-line tool configured and authenticated
- The NFD operator must be installed via the Operator Lifecycle Manager (OLM)

If no NFD operator subscription is found, the rule is marked as Not Applicable since NFD is not deployed on the cluster.

## Impact

If the NFD operator pods are unhealthy:

- **Missing node labels**: Nodes may not have hardware feature labels (CPU flags, topology, NUMA, etc.), causing workloads that depend on specific hardware features to fail scheduling
- **Stale labels**: If the NFD worker pods are down, newly discovered hardware changes won't be reflected in node labels
- **Operator functionality degraded**: The NFD controller manager being unhealthy prevents the operator from reconciling its custom resources
- **Downstream operators affected**: Operators that depend on NFD labels (e.g., GPU operator, SRIOV operator) may not function correctly

## Root Cause

Common scenarios that may lead to unhealthy NFD pods:

- The NFD operator was recently installed and pods are still starting up
- Resource constraints on nodes preventing pods from being scheduled or running
- Image pull failures due to network issues or registry unavailability
- NFD custom resource misconfiguration causing the controller to crash-loop
- Node taints or tolerations preventing NFD worker pods from being scheduled
- Cluster upgrade in progress affecting the NFD operator deployment

## Diagnostics

### 1. Check NFD operator subscription

```
oc get subscriptions.operators.coreos.com --all-namespaces | grep nfd
```

### 2. Check NFD pods status

```
oc get pods -n openshift-nfd
```

Expected output: All pods should show `Running` status with all containers ready (e.g., `1/1`).

### 3. Check pod details for unhealthy pods

```
oc describe pod <pod-name> -n openshift-nfd
```

Look for:
- Events indicating scheduling failures, image pull errors, or crash loops
- Container status showing restart counts or error states

### 4. Check NFD operator logs

```
# Controller manager logs
oc logs -n openshift-nfd deployment/nfd-controller-manager

# Worker daemonset logs
oc logs -n openshift-nfd daemonset/nfd-worker
```

### 5. Check NFD custom resource

```
oc get nodefeaturediscovery -n openshift-nfd -o yaml
```

## Solution

### If NFD pods are in Pending state:

Check node resources and scheduling constraints:

```
# Check node resources
oc adm top nodes

# Check if there are taints preventing scheduling
oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### If NFD pods are crash-looping:

Check logs and events:

```
# Check recent events
oc get events -n openshift-nfd --sort-by='.lastTimestamp'

# Check pod logs (including previous container)
oc logs -n openshift-nfd <pod-name> --previous
```

### If NFD pods have image pull errors:

```
# Check image pull status
oc get pods -n openshift-nfd -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.state}{"\n"}{end}{end}'

# Verify catalog source is available
oc get catalogsource -n openshift-marketplace
```

### If NFD operator needs to be reinstalled:

```
# Delete and recreate the subscription
oc delete subscription nfd -n openshift-nfd
oc delete csv -n openshift-nfd --all

# Reinstall via OperatorHub or create subscription manually
```

### Verify the fix:

```
# Confirm all NFD pods are running and ready
oc get pods -n openshift-nfd

# Verify NFD labels are present on nodes
oc get nodes -o json | jq '.items[].metadata.labels | with_entries(select(.key | startswith("feature.node.kubernetes.io")))'
```

## Resources

- [OpenShift Documentation - Node Feature Discovery Operator](https://docs.openshift.com/container-platform/latest/hardware_enablement/psap-node-feature-discovery-operator.html)
- [NFD Operator GitHub](https://github.com/openshift/cluster-nfd-operator)
- [Upstream NFD Project](https://github.com/kubernetes-sigs/node-feature-discovery)