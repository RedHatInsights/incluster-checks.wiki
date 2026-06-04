## Description

This rule verifies that the Fence Agents Remediation (FAR) operator pods run as a non-root user with proper security context configuration. Running containers as root is a security risk that can lead to privilege escalation and container breakout.

The rule checks three conditions:

1. The FAR operator has been installed via a Subscription (package name `fence-agents-remediation`)
2. Pod-level `securityContext.runAsNonRoot` is set to `true` for all FAR pods
3. No container or init container runs as root (`runAsUser != 0`)

## Prerequisites

- Access to the OpenShift cluster with permissions to list operator subscriptions and pods
- The `oc` command-line tool configured and authenticated
- The FAR operator must be installed via the Operator Lifecycle Manager (OLM)

If no FAR operator subscription is found, the rule is marked as Not Applicable since FAR is not deployed on the cluster.

## Impact

If FAR containers run as root:

- **Privilege escalation risk**: A compromised root container can escape the container sandbox and gain host-level access
- **Non-compliance**: Running as root violates OpenShift security best practices and may fail security audits
- **Pod Security Standards violation**: Clusters enforcing `restricted` Pod Security Standards will reject pods running as root
- **Lateral movement**: A root container can potentially access secrets and resources of other workloads on the same node

## Root Cause

Common scenarios that may lead to FAR containers running as root:

- Older versions of the FAR operator that did not set `runAsNonRoot: true` in the deployment spec
- Manual modifications to the FAR operator deployment or pod security context
- Custom FAR operator builds without proper security hardening
- Operator reinstalled from a source that lacks the non-root security context settings

## Diagnostics

### 1. Check FAR pod security context

```
oc get pods -n openshift-workload-availability -l app.kubernetes.io/name=fence-agents-remediation-operator -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}  runAsNonRoot: {.spec.securityContext.runAsNonRoot}{"\n"}{end}'
```

### 2. Check container-level runAsUser

```
oc get pods -n openshift-workload-availability -l app.kubernetes.io/name=fence-agents-remediation-operator -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range .spec.containers[*]}  container {.name}: runAsUser={.securityContext.runAsUser}{"\n"}{end}{range .spec.initContainers[*]}  initContainer {.name}: runAsUser={.securityContext.runAsUser}{"\n"}{end}{end}'
```

### 3. Verify the running user inside the container

```
oc exec -n openshift-workload-availability <pod-name> -- id
```

Expected output should show a non-root UID (e.g., `uid=65532`).

### 4. Check the FAR operator deployment spec

```
oc get deployment -n openshift-workload-availability fence-agents-remediation-controller-manager -o yaml | grep -A5 securityContext
```

## Solution

### If pod-level runAsNonRoot is not set:

This is typically resolved by upgrading the FAR operator to a version that includes proper security context settings:

```
# Check current FAR operator version
oc get csv -n openshift-workload-availability | grep fence-agents-remediation

# Check for available updates
oc get subscription fence-agents-remediation -n openshift-workload-availability -o jsonpath='{.status.currentCSV}'
```

### If a container runs as root (runAsUser=0):

Check if the deployment spec has been manually modified:

```
# Check if the deployment differs from the operator-managed version
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability -o yaml
```

If manually modified, delete the deployment and let the operator recreate it:

```
oc delete deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
```

### Verify the fix:

```
# Confirm pods are running as non-root
oc get pods -n openshift-workload-availability -l app.kubernetes.io/name=fence-agents-remediation-operator -o jsonpath='{range .items[*]}{.metadata.name}: runAsNonRoot={.spec.securityContext.runAsNonRoot}{"\n"}{end}'
```

## Resources

- [OpenShift Documentation - Fence Agents Remediation Operator](https://docs.openshift.com/container-platform/4.18/nodes/nodes/eco-fence-agents-remediation-operator.html)
- [OpenShift Documentation - Nodes Pods Configuration](https://docs.openshift.com/container-platform/4.18/nodes/pods/nodes-pods-configuring.html)
