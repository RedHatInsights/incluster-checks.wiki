## Description

This rule verifies that no pods exist in the `openshift-network-diagnostics` namespace on edge/SNO (Single Node OpenShift) clusters where network diagnostics has been disabled. It checks two conditions:

1. The network operator `disableNetworkDiagnostics` is explicitly set to `true`
2. No pods remain running in the `openshift-network-diagnostics` namespace

On edge clusters, network diagnostics should be disabled to reduce resource usage and minimize unnecessary workloads on resource-constrained nodes.

## Prerequisites

- Access to the OpenShift cluster with permissions to read the network operator configuration and list pods
- The `oc` command-line tool configured and authenticated
- The network operator must have `disableNetworkDiagnostics` explicitly set to `true`

If the network operator does not have `disableNetworkDiagnostics: true`, the rule is marked as **Not Applicable** since network diagnostics is intentionally enabled.

## Impact

If network diagnostics is supposed to be disabled but pods remain in the `openshift-network-diagnostics` namespace:

- **Resource waste**: Network diagnostics pods (network-check-source, network-check-target) consume CPU and memory on resource-constrained edge/SNO nodes
- **Unnecessary network traffic**: Diagnostic pods continuously generate network check traffic between nodes
- **Configuration drift**: Indicates the network diagnostics disablement did not take effect properly

## Root Cause

Common scenarios that may lead to leftover network diagnostics pods:

- The `disableNetworkDiagnostics` was set to `true` but the cluster-network-operator failed to clean up existing pods
- A cluster upgrade or rollback reverted the network diagnostics state without cleaning up pods
- The cluster-network-operator pod was restarted and the setting was overridden during reconciliation (known issue in OCP < 4.12)
- Network or API server issues prevented the operator from completing the teardown

## Diagnostics

### 1. Check network operator disableNetworkDiagnostics setting

```bash
oc get network.operator.openshift.io cluster -o jsonpath='{.spec.disableNetworkDiagnostics}'
```

Expected output for disabled diagnostics: `true`

### 2. Check for pods in the openshift-network-diagnostics namespace

```bash
oc get pods -n openshift-network-diagnostics
```

Expected output when diagnostics is properly disabled: `No resources found in openshift-network-diagnostics namespace.`

### 3. Check cluster-network-operator status

```bash
oc get pods -n openshift-network-operator
oc logs -n openshift-network-operator deployment/network-operator --tail=50
```

Look for:
- Errors related to network diagnostics reconciliation
- Events indicating failure to remove diagnostics resources

### 4. Check for other resources in the namespace

```bash
oc get all -n openshift-network-diagnostics
```

## Solution

### If network diagnostics should be disabled and pods remain:

**Verify the setting is correctly applied:**

```bash
oc get network.operator.openshift.io cluster -o jsonpath='{.spec.disableNetworkDiagnostics}'
```

**If the setting is not applied, disable network diagnostics:**

```bash
oc patch network.operator.openshift.io cluster --type merge \
  -p '{"spec":{"disableNetworkDiagnostics":true}}'
```

**If pods persist after disabling, force removal:**

```bash
# Delete remaining pods
oc delete pods --all -n openshift-network-diagnostics

# Verify pods are gone and don't reappear
oc get pods -n openshift-network-diagnostics -w
```

**If pods keep reappearing, check the network operator:**

```bash
# Restart the cluster-network-operator to force reconciliation
oc delete pods -n openshift-network-operator -l name=network-operator

# Monitor the operator logs
oc logs -n openshift-network-operator deployment/network-operator -f
```

### If network diagnostics should actually be enabled:

```bash
# Re-enable network diagnostics
oc patch network.operator.openshift.io cluster --type merge \
  -p '{"spec":{"disableNetworkDiagnostics":false}}'

# Verify diagnostics pods come up
oc get pods -n openshift-network-diagnostics -w
```

### Verify the fix:

```bash
# Confirm no pods in openshift-network-diagnostics namespace
oc get pods -n openshift-network-diagnostics

# Confirm operator setting
oc get network.operator.openshift.io cluster -o jsonpath='{.spec.disableNetworkDiagnostics}'
```

## Resources

- [OpenShift Documentation - Cluster Network Operator](https://docs.openshift.com/container-platform/latest/networking/cluster-network-operator.html)
- [ZTP SNO Network Diagnostics Disable](https://github.com/openshift-kni/cnf-features-deploy/commit/e4af45709feb13fa6c8635223327b0ef2e2efd9a)
- [eco-gotests - ZTP Spoke Checker (test 60904)](https://github.com/rh-ecosystem-edge/eco-gotests/blob/main/tests/cnf/ran/gitopsztp/tests/ztp-spoke-checker.go)
