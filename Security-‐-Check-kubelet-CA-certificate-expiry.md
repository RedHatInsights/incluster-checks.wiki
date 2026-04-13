## Description

This rule checks the expiry status of the kubelet CA (Certificate Authority) certificate in OpenShift clusters. The kubelet CA is stored in the `kube-apiserver-to-kubelet-signer` secret in the `openshift-kube-apiserver-operator` namespace and is critical for kubelet authentication.

This is a **CRITICAL** check because if the kubelet CA expires, all kubelet node certificates signed by this CA become invalid, causing cluster-wide authentication failure and complete loss of node communication.

The rule fails if the CA certificate will expire within **30 days** or has already expired.

## Prerequisites

*   Cluster-level access to read secrets in the `openshift-kube-apiserver-operator` namespace
*   `oc` command-line tool with appropriate permissions

## Impact

An expired kubelet CA certificate causes catastrophic cluster failure:

*   **Complete node communication breakdown**: All kubelet node certificates become invalid immediately when the CA expires
*   **Cluster authentication failure**: API server cannot authenticate kubelets, preventing all node operations
*   **Workload disruptions**: All pods become unreachable and unmanageable
*   **Recovery complexity**: Requires manual certificate rotation procedures and may require cluster rebuild in severe cases
*   **Time-sensitive**: Once expired, the cluster is effectively non-functional

## Root Cause

*   **Failed automatic CA rotation**: The kubelet CA should auto-rotate at ~80% of its lifecycle (~292 days, leaving ~73 days remaining). If the certificate reaches 30 days remaining, CA auto-rotation has been failing for approximately **11 months**.
*   **kube-apiserver-operator issues**: The operator responsible for CA rotation may be degraded or failing
*   **Insufficient monitoring**: CA expiry went unnoticed despite months of rotation failures
*   **Version-specific bugs**: Certain OpenShift versions may have bugs preventing automatic CA rotation
*   **Manual intervention required**: Some cluster configurations require manual CA rotation

## Diagnostics

Check the kubelet CA certificate expiry using `oc`:

```bash
# View the kubelet CA secret
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator -o yaml

# Extract and check the certificate expiry date
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -enddate -noout

Check kube-apiserver-operator status:


# Check operator health
oc get clusteroperator kube-apiserver

# Review operator logs for rotation failures
oc logs -n openshift-kube-apiserver-operator \
  deployment/kube-apiserver-operator --tail=100 | grep -i "signer\|rotation\|certificate"
Check CA rotation history:

# Check secret age and recent updates
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator \
  -o jsonpath='{.metadata.creationTimestamp}{"\n"}'

## Solution
1. Verify operator health
Ensure kube-apiserver-operator is running correctly:


oc get clusteroperator kube-apiserver
oc get pods -n openshift-kube-apiserver-operator
2. Check for known issues
Review your OpenShift version for known CA rotation bugs:


# Check OpenShift version
oc version

# Review operator events
oc get events -n openshift-kube-apiserver-operator --sort-by='.lastTimestamp'
3. Trigger manual CA rotation
If automatic rotation has failed, manual CA rotation may be required.

WARNING: Manual CA rotation is a critical operation that can cause temporary service disruption. Follow official Red Hat documentation exactly and plan for maintenance window.

Consult Red Hat Support or official documentation for your specific OpenShift version before attempting manual CA rotation.

4. Upgrade cluster
If the issue is due to a known bug in your OpenShift version that has been fixed in newer releases, upgrade the cluster.

5. Contact Red Hat Support
If CA expiry is imminent (< 7 days), contact Red Hat Support immediately. This is a critical situation requiring expert assistance.

## Resources
[OpenShift - Certificate types and descriptions](https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/security_and_compliance/certificate-types-and-descriptions)
[OpenShift - Recovering from expired control plane certificates](https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-3-expired-certs.html)
[Red Hat Support - Understanding certificate rotation in OpenShift](https://access.redhat.com/articles/5651341)