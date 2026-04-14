## Description

This check validates the expiration date of the kubelet CA (Certificate Authority) certificate in OpenShift clusters.

**What it checks:**
- Kubelet CA certificate stored in the `kube-apiserver-to-kubelet-signer` secret
- Located in `openshift-kube-apiserver-operator` namespace
- Alerts when certificate expires within 30 days or has already expired

**Severity:** CRITICAL

**Failure threshold:** 30 days remaining

**Why it matters:**
The kubelet CA is critical for cluster node authentication. If it expires:
- All kubelet node certificates become invalid immediately
- Cluster authentication breaks completely
- All nodes lose communication with the API server
- Cluster becomes non-functional

**Background:**
- Kubelet CA is valid for 365 days
- Should auto-rotate at ~80% lifecycle (~292 days after creation, leaving ~73 days remaining)
- If certificate reaches 30 days remaining, CA rotation has been failing for ~11 months

## Prerequisites

**Required access:**
- Cluster admin privileges to read secrets in `openshift-kube-apiserver-operator` namespace
- `oc` CLI configured with cluster access

**Required tools:**
- OpenSSL (for manual verification)
- `oc` command-line tool

## Impact

**When the kubelet CA expires:**

1. **Immediate cluster failure**
   - All kubelet certificates become invalid
   - Nodes cannot authenticate with the API server
   - Workloads stop functioning

2. **No graceful degradation**
   - Unlike node certificates that fail one at a time, CA expiry affects ALL nodes simultaneously
   - Recovery requires emergency maintenance window

3. **Extended outage**
   - CA rotation is not instant
   - Requires operator intervention and cluster-wide certificate regeneration

## Root Cause

**Common reasons for CA rotation failure:**

1. **Automatic rotation failure**
   - `kube-apiserver-operator` is degraded or not running correctly
   - Operator unable to write new CA to secret
   - Insufficient RBAC permissions for the operator

2. **OpenShift version bugs**
   - Known issues in specific OpenShift versions affecting CA rotation
   - Upgrade required to fix rotation mechanism

3. **Monitoring gaps**
   - Alerts not configured for CA expiry
   - Rotation failures not visible in operator logs

## Diagnostics

Check the kubelet CA certificate expiry using `oc`:

```bash
# View the kubelet CA secret
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator -o yaml

# Extract and check the certificate expiry date
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -enddate -noout
```

Check kube-apiserver-operator status:

```bash
# Check operator health
oc get clusteroperator kube-apiserver

# Review operator logs for rotation failures
oc logs -n openshift-kube-apiserver-operator \
  deployment/kube-apiserver-operator --tail=100 | grep -i "signer\|rotation\|certificate"
```

Check CA rotation history:

```bash
# Check secret age and recent updates
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator \
  -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
```

## Solution

### 1. Verify operator health

Ensure kube-apiserver-operator is running correctly:

```bash
oc get clusteroperator kube-apiserver
oc get pods -n openshift-kube-apiserver-operator
```

### 2. Check for known issues

Review your OpenShift version for known CA rotation bugs:

```bash
# Check OpenShift version
oc version

# Review operator events
oc get events -n openshift-kube-apiserver-operator --sort-by='.lastTimestamp'
```

### 3. Trigger manual CA rotation

If automatic rotation has failed, manual CA rotation may be required.

**WARNING:** This requires maintenance window and coordination with Red Hat Support.

```bash
# Contact Red Hat Support before proceeding
# Manual rotation steps are version-specific and require careful planning
```

### 4. Emergency response (< 7 days remaining)

If expiration is imminent:

1. **Open emergency support case** with Red Hat immediately
2. **Schedule maintenance window** for CA rotation
3. **Prepare rollback plan** in case rotation fails
4. **Document current state** before making changes

### 5. Post-rotation verification

After rotation (automatic or manual):

```bash
# Verify new CA expiry date
oc get secret kube-apiserver-to-kubelet-signer -n openshift-kube-apiserver-operator \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -enddate -noout

# Confirm operator is healthy
oc get clusteroperator kube-apiserver

# Check node certificates are being renewed
oc get csr
```

## Resources

- [OpenShift Certificate Management Documentation](https://docs.openshift.com/container-platform/latest/security/certificates/replacing-default-ingress-certificate.html)
- [Kubernetes PKI Certificates and Requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)
- Red Hat Support: Open a support case for CA rotation assistance
- [OpenShift Certificate Expiry Monitoring](https://docs.openshift.com/container-platform/latest/security/certificate_types_descriptions/proxy-certificates.html)