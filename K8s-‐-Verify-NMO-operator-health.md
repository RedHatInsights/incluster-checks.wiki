## Description

This rule verifies the health of the Node Maintenance Operator (NMO) on OpenShift clusters. NMO provides declarative node maintenance for OpenShift clusters, enabling administrators to cordon and drain nodes safely through NodeMaintenance custom resources.

The rule checks two conditions:

1. The NMO operator has been installed via a Subscription (package name `node-maintenance-operator`)
2. All pods in the `openshift-workload-availability` namespace are Running with all containers ready

## Prerequisites

- Access to the OpenShift cluster with permissions to list operator subscriptions and pods
- The `oc` command-line tool configured and authenticated
- The NMO operator must be installed via the Operator Lifecycle Manager (OLM)

If no NMO operator subscription is found, the rule is marked as Not Applicable since NMO is not deployed on the cluster.

## Impact

If the NMO operator pods are unhealthy:

- No declarative node maintenance: Administrators cannot use NodeMaintenance custom resources to safely cordon and drain nodes
- Unsafe maintenance procedures: Without NMO, manual cordon and drain operations risk workload disruption if steps are missed or performed incorrectly
- Workload availability risk: Nodes cannot be gracefully drained before maintenance, potentially causing unplanned workload interruptions
- Delayed maintenance operations: Hardware repairs, firmware upgrades, and OS updates are blocked until NMO is restored

## Root Cause

Common scenarios that may lead to unhealthy NMO pods:

- The NMO operator was recently installed and pods are still starting up
- Resource constraints on nodes preventing pods from being scheduled or running
- Image pull failures due to network issues or registry unavailability
- NodeMaintenance custom resource misconfiguration causing the controller to crash-loop
- Cluster upgrade in progress affecting the NMO operator deployment

## Diagnostics

### 1. Check NMO operator subscription

```bash
oc get subscriptions.operators.coreos.com --all-namespaces | grep node-maintenance-operator
```

### 2. Check NMO pods status

```bash
oc get pods -n openshift-workload-availability
```

Expected output: All pods should show `Running` status with all containers ready (e.g., `1/1`).

### 3. Check pod details for unhealthy pods

```bash
# Replace <pod-name> with the name of the unhealthy pod
oc describe pod <pod-name> -n openshift-workload-availability
```

Look for:

- Events indicating scheduling failures, image pull errors, or crash loops
- Container status showing restart counts or error states

### 4. Check NMO operator logs

```bash
oc logs -n openshift-workload-availability deployment/node-maintenance-operator-controller-manager
```

### 5. Check NMO ClusterServiceVersion

```bash
oc get csv -n openshift-workload-availability | grep node-maintenance-operator
```

## Solution

### If NMO pods are in Pending state:

Check node resources and scheduling constraints:

```bash
# Check node resources
oc adm top nodes

# Check if there are taints preventing scheduling
oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### If NMO pods are crash-looping:

Check logs and events:

```bash
# Check recent events
oc get events -n openshift-workload-availability --sort-by='.lastTimestamp'

# Check pod logs (including previous container), replace <pod-name> with the NMO pod name
oc logs -n openshift-workload-availability <pod-name> --previous
```

### If NMO pods have image pull errors:

```bash
# Check image pull status
oc get pods -n openshift-workload-availability -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.state}{"\n"}{end}{end}'

# Verify catalog source is available
oc get catalogsource -n openshift-marketplace
```

### If NMO operator needs to be reinstalled:

```bash
# Delete and recreate the subscription
oc delete subscription node-maintenance-operator -n openshift-workload-availability
oc delete csv -n openshift-workload-availability --all

# Reinstall via OperatorHub or create subscription manually
```

### Verify the fix:

```bash
# Confirm all NMO pods are running and ready
oc get pods -n openshift-workload-availability

# Verify NMO CSV status
oc get csv -n openshift-workload-availability | grep node-maintenance-operator
```

## Resources

- [Workload Availability - Node Maintenance Operator](https://docs.redhat.com/en/documentation/workload_availability_for_red_hat_openshift/24.1/html/remediation_fencing_and_maintenance/node-maintenance-operator)
- [OpenShift - Working with Node Maintenance](https://docs.openshift.com/container-platform/4.18/nodes/nodes/eco-node-maintenance-operator.html)
