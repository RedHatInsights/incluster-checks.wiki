## Description

This rule verifies the health of the Advanced Cluster Management (ACM) operator on OpenShift hub clusters. ACM orchestrates multicluster lifecycle management, enabling centralized cluster provisioning, configuration, and policy enforcement across a fleet of managed clusters.

The rule checks two conditions:

1. The ACM operator has been installed via a Subscription (package name `advanced-cluster-management`)
2. All pods in the `open-cluster-management` namespace are Running with all containers ready

## Prerequisites

- Access to the OpenShift cluster with permissions to list operator subscriptions and pods
- The `oc` command-line tool configured and authenticated
- The ACM operator must be installed via the Operator Lifecycle Manager (OLM)

If no ACM operator subscription is found, the rule is marked as Not Applicable since ACM is not deployed on the cluster.

## Impact

If the ACM operator pods are unhealthy:

- **Loss of multicluster management**: The hub cannot provision, import, or manage spoke clusters
- **Policy enforcement stopped**: Governance policies will not be propagated or enforced on managed clusters
- **Observability gaps**: Multicluster observability and search functionality become unavailable
- **Application lifecycle disrupted**: Application subscriptions and channels cannot be reconciled across managed clusters
- **Cluster inventory stale**: The hub console will not reflect the current state of managed clusters

## Root Cause

Common scenarios that may lead to unhealthy ACM pods:

- The ACM operator was recently installed and pods are still starting up
- Resource constraints on the hub cluster preventing pods from being scheduled or running
- Image pull failures due to network issues or registry unavailability
- MultiClusterHub custom resource misconfiguration causing components to crash-loop
- Cluster upgrade in progress affecting the ACM operator deployment
- Insufficient etcd or storage capacity on the hub cluster under high managed-cluster counts

## Diagnostics

### 1. Check ACM operator subscription

```
oc get subscriptions.operators.coreos.com --all-namespaces | grep advanced-cluster-management
```

### 2. Check ACM pods status

```
oc get pods -n open-cluster-management
```

Expected output: All pods should show `Running` status with all containers ready (e.g., `1/1`).

### 3. Check pod details for unhealthy pods

```
oc describe pod <pod-name> -n open-cluster-management
```

Look for:
- Events indicating scheduling failures, image pull errors, or crash loops
- Container status showing restart counts or error states

### 4. Check ACM operator logs

```
# MultiClusterHub operator logs
oc logs -n open-cluster-management deployment/multiclusterhub-operator

# Policy propagator logs
oc logs -n open-cluster-management deployment/grc-policy-propagator
```

### 5. Check MultiClusterHub custom resource

```
oc get multiclusterhub -n open-cluster-management -o yaml
```

## Solution

### If ACM pods are in Pending state:

Check node resources and scheduling constraints:

```
# Check node resources
oc adm top nodes

# Check if there are taints preventing scheduling
oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### If ACM pods are crash-looping:

Check logs and events:

```
# Check recent events
oc get events -n open-cluster-management --sort-by='.lastTimestamp'

# Check pod logs (including previous container)
oc logs -n open-cluster-management <pod-name> --previous
```

### If ACM pods have image pull errors:

```
# Check image pull status
oc get pods -n open-cluster-management -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.state}{"\n"}{end}{end}'

# Verify catalog source is available
oc get catalogsource -n openshift-marketplace
```

### If ACM operator needs to be reinstalled:

```
# Delete and recreate the subscription
oc delete subscription advanced-cluster-management -n open-cluster-management
oc delete csv -n open-cluster-management --all

# Reinstall via OperatorHub or create subscription manually
```

### Verify the fix:

```
# Confirm all ACM pods are running and ready
oc get pods -n open-cluster-management

# Verify MultiClusterHub status
oc get multiclusterhub -n open-cluster-management -o jsonpath='{.items[0].status.phase}'
```

## Resources

- [Red Hat ACM Installation Guide](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.12/html/install/installing#installing-while-connected-online)
- [Red Hat ACM Troubleshooting](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.12/html/troubleshooting/troubleshooting)
- [ACM GitHub Repository](https://github.com/stolostron)
