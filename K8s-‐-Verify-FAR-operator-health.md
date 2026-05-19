## Description

This rule verifies the health of the Fence Agents Remediation (FAR) operator on OpenShift clusters. FAR enables automatic remediation of unhealthy nodes using fence agents, which is critical for maintaining node health and high availability in bare-metal clusters.

The rule checks two conditions:

1. The FAR operator has been installed via a Subscription (package name `fence-agents-remediation`)
2. All pods in the `openshift-workload-availability` namespace are Running with all containers ready

## Prerequisites

- Access to the OpenShift cluster with permissions to list operator subscriptions and pods
- The `oc` command-line tool configured and authenticated
- The FAR operator must be installed via the Operator Lifecycle Manager (OLM)

If no FAR operator subscription is found, the rule is marked as Not Applicable since FAR is not deployed on the cluster.

## Impact

If the FAR operator pods are unhealthy:

- **No automatic node remediation**: Unhealthy nodes will not be automatically fenced and recovered, requiring manual intervention
- **Cluster availability degraded**: Workloads on failed nodes will remain stuck until manual remediation is performed
- **SLA violations**: Prolonged node failures without automatic remediation can breach availability targets
- **Data integrity risk**: Without proper fencing, split-brain scenarios may occur in stateful workloads

## Root Cause

Common scenarios that may lead to unhealthy FAR pods:

- The FAR operator was recently installed and pods are still starting up
- Resource constraints on nodes preventing pods from being scheduled or running
- Image pull failures due to network issues or registry unavailability
- FenceAgentsRemediation custom resource misconfiguration causing the controller to crash-loop
- Cluster upgrade in progress affecting the FAR operator deployment
- Missing or misconfigured fence agent credentials

## Diagnostics

### 1. Check FAR operator subscription

```
oc get subscriptions.operators.coreos.com --all-namespaces | grep fence-agents-remediation
```

### 2. Check FAR pods status

```
oc get pods -n openshift-workload-availability
```

Expected output: All pods should show `Running` status with all containers ready (e.g., `1/1`).

### 3. Check pod details for unhealthy pods

```
oc describe pod <pod-name> -n openshift-workload-availability
```

Look for:
- Events indicating scheduling failures, image pull errors, or crash loops
- Container status showing restart counts or error states

### 4. Check FAR operator logs

```
oc logs -n openshift-workload-availability deployment/fence-agents-remediation-controller-manager
```

### 5. Check FAR ClusterServiceVersion

```
oc get csv -n openshift-workload-availability | grep fence-agents-remediation
```

## Solution

### If FAR pods are in Pending state:

Check node resources and scheduling constraints:

```
# Check node resources
oc adm top nodes

# Check if there are taints preventing scheduling
oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

### If FAR pods are crash-looping:

Check logs and events:

```
# Check recent events
oc get events -n openshift-workload-availability --sort-by='.lastTimestamp'

# Check pod logs (including previous container)
oc logs -n openshift-workload-availability <pod-name> --previous
```

### If FAR pods have image pull errors:

```
# Check image pull status
oc get pods -n openshift-workload-availability -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.state}{"\n"}{end}{end}'

# Verify catalog source is available
oc get catalogsource -n openshift-marketplace
```

### If FAR operator needs to be reinstalled:

```
# Delete and recreate the subscription
oc delete subscription fence-agents-remediation -n openshift-workload-availability
oc delete csv -n openshift-workload-availability --all

# Reinstall via OperatorHub or create subscription manually
```

### Verify the fix:

```
# Confirm all FAR pods are running and ready
oc get pods -n openshift-workload-availability

# Verify FAR CSV status
oc get csv -n openshift-workload-availability | grep fence-agents-remediation
```

## Resources

- [OpenShift Documentation - Fence Agents Remediation Operator](https://docs.openshift.com/container-platform/4.18/nodes/nodes/eco-fence-agents-remediation-operator.html)
- [FAR Operator GitHub](https://github.com/medik8s/fence-agents-remediation)
- [eco-gotests FAR tests](https://github.com/rh-ecosystem-edge/eco-gotests/tree/main/tests/rhwa/far-operator)
