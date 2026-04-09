## Description

This OpenShift security check validates that ETCD certificates on nodes haven't expired or are about to expire within 30 days. The check monitors ETCD serving and peer certificates which have 3-year validity periods and are not rotated automatically.

## Certificate Paths Monitored
- etcd serving certificates: `/etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-serving-*.crt`
- etcd peer certificates: `/etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-peer-*.crt`

The rule warns if any certificate will expire within **30 days** and fails if any certificate has already expired.

## Prerequisites

- `openssl` must be available on the node.

## Impact

Expired or soon-to-expire node certificates can cause severe cluster disruptions:
- ETCD cluster instability and potential quorum loss
- Control plane components unable to communicate with ETCD
- Cluster management operations failures
- API server becoming unavailable

## Root Cause

- Certificates approaching their 3-year expiration without renewal
- Incomplete cluster upgrades leaving stale certificates
- Time synchronization problems between nodes causing incorrect expiry calculations
- Long-running clusters without proper certificate lifecycle management

## Diagnostics

Check the expiry date of node certificates using `openssl`:
```bash
# Check etcd serving certificate (replace <node-name> with actual node name)
openssl x509 -enddate -noout -in /etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-serving-<node-name>.crt

# Check etcd peer certificate (replace <node-name> with actual node name)
openssl x509 -enddate -noout -in /etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-peer-<node-name>.crt

# List all etcd certificates with details:
ls -l /etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/
 
```

Verify node time synchronization:
```bash
timedatectl status
chronyc tracking
```


## Solution

Follow the OpenShift documentation for manual etcd certificate rotation if automatic rotation has failed.

## Resources

- [OpenShift - Recovering from expired control plane certificates](https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-3-expired-certs.html)
- [OpenShift - Certificate types and descriptions](https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/security_and_compliance/certificate-types-and-descriptions)