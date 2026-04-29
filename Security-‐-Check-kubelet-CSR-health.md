# Security ‐ Check kubelet CSR health

## Description

This rule checks kubelet Certificate Signing Request (CSR) health by monitoring CSRs in Pending or Denied states. Kubelet node certificates rotate automatically every 30 days, and when this rotation mechanism fails, CSRs remain stuck in Pending or Denied state.

The rule returns a **WARNING** status if any kubelet CSRs are found in Pending or Denied state, indicating the automatic rotation mechanism is not working properly.

## Prerequisites

*   Cluster-level access to list Certificate Signing Requests (`oc get csr`).
*   `oc` CLI should be available and authenticated.

## Impact

When kubelet CSRs are stuck in Pending or Denied state:

*   **Certificate rotation failure**: The 30-day automatic certificate rotation mechanism is broken. Node certificates will not renew automatically.
*   **Future authentication failures**: If CSRs remain pending and node certificates expire after 30 days, kubelet authentication to the API server will fail.
*   **Node connectivity loss**: Expired kubelet certificates prevent nodes from communicating with the cluster, resulting in node NotReady status.
*   **Pod scheduling failures**: Nodes with expired certificates cannot schedule new pods or manage existing workloads.
*   **Manual intervention required**: Administrators must manually approve pending CSRs to restore rotation, adding operational overhead.

## Root Cause

Common reasons for kubelet CSR rotation failures:

*   **Approval controller issues**: The cluster's CSR approval controller (kube-controller-manager) may be misconfigured or failing to auto-approve node CSRs.
*   **RBAC policy changes**: Modified RBAC policies may prevent the system from automatically approving kubelet CSRs.
*   **Certificate authority issues**: Problems with the cluster's CA certificate can prevent CSR signing.
*   **Denied CSRs**: Manually denied CSRs indicate an administrator explicitly rejected the certificate request, possibly due to security concerns.
*   **Controller manager degradation**: The kube-controller-manager may be degraded or restarting frequently, preventing CSR processing.
*   **Node certificate bootstrap failures**: Issues during node bootstrap can leave CSRs in pending state.

## Diagnostics

List and inspect all Certificate Signing Requests:

```bash
# List all CSRs with their status
oc get csr

# List only pending CSRs
oc get csr | grep Pending

# List only denied CSRs
oc get csr | grep Denied

# Get detailed information about a specific CSR
oc describe csr <csr-name>

# Filter kubelet-specific CSRs (username starts with system:node:)
oc get csr -o json | jq '.items[] | select(.spec.username | startswith("system:node:"))'
```

Check controller manager status:

```bash
# Check if kube-controller-manager pods are running
oc get pods -n openshift-kube-controller-manager

# Check controller manager logs for CSR approval issues
oc logs -n openshift-kube-controller-manager <controller-manager-pod> | grep -i csr

# Check cluster operator status
oc get clusteroperator kube-controller-manager
```

Verify CSR auto-approval configuration:

```bash
# Check if the CSR approver is enabled in the controller manager
oc get clusteroperator kube-controller-manager -o yaml

# Check for related events
oc get events -A | grep -i csr
```

## Solution

### For Pending CSRs

1.  **Review and manually approve pending kubelet CSRs**:

```bash
# List pending CSRs to review them first
oc get csr | grep Pending

# Approve each CSR individually after verification
oc adm certificate approve <csr-name>
```

**IMPORTANT:** Always review CSRs before approving. Verify the `username` field contains `system:node:` to confirm it's a legitimate kubelet CSR.

2.  **Verify CSR approval after manual approval**:

```bash
# Check that the CSR is now approved
oc get csr <csr-name>

# Verify the certificate was issued
oc get csr <csr-name> -o yaml | grep -A 5 status
```

3.  **Investigate controller manager if CSRs keep accumulating**:

```bash
# Check controller manager health
oc get clusteroperator kube-controller-manager

# Review controller manager logs
oc logs -n openshift-kube-controller-manager deployment/kube-controller-manager
```

4.  **Verify RBAC permissions for CSR approval**:

```bash
# Check if system:certificates.k8s.io:certificatesigningrequests:nodeclient has approve permissions
oc describe clusterrole system:certificates.k8s.io:certificatesigningrequests:nodeclient
```

### For Denied CSRs

**⚠️ WARNING:** Denied CSRs may indicate a security issue. Do NOT approve without investigation.

1.  **Gather information about the denied CSR**:

```bash
# Get detailed CSR information
oc describe csr <denied-csr-name>

# View the CSR details including username
oc get csr <denied-csr-name> -o yaml

# Check for related events
oc get events -A | grep -i csr
```

2.  **Verify the CSR is for a legitimate cluster node**:

```bash
# Confirm the node exists and is known
oc get nodes | grep <node-name>

# Check node status
oc get node <node-name>
```

3.  **Contact Red Hat Support**:

*   **Do NOT approve denied CSRs without support guidance**
*   Open a support case explaining the denied CSR situation
*   Provide the CSR details from step 1
*   Follow support's recommendations for resolution

Denied CSRs require careful investigation to rule out security issues. Red Hat Support can help determine if approval is safe or if further action is needed.

### Preventive Measures

1.  **Monitor CSR approval automation**:

```bash
# Set up monitoring alerts for pending CSRs
# (Add to your monitoring system)
```

2.  **Ensure controller manager is healthy**:

```bash
# Regularly check controller manager status
oc get clusteroperator kube-controller-manager
```

3.  **Review CSR approval policies**:

*   Ensure automatic CSR approval is enabled for kubelet certificates
*   Verify RBAC policies haven't been modified to block approval

## Resources

*   [Kubernetes - Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
*   [Kubelet TLS Bootstrapping](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
*   [OpenShift - Controller Manager](https://docs.openshift.com/container-platform/latest/operators/operator-reference.html#kube-controller-manager-operator_cluster-operators-ref)