## Description

This rule checks certificate expiry dates on OpenShift nodes. It validates that certificates in common node-level paths are not expired or expiring soon.

The following certificate paths are checked:
- `/var/lib/kubelet/pki/kubelet-client-current.pem`
- `/var/lib/kubelet/pki/kubelet-server-current.pem`
- `/etc/kubernetes/static-pod-certs/secrets/etcd-all-certs/etcd-serving-*.crt`
- `/etc/kubernetes/static-pod-certs/secrets/etcd-all-certs/etcd-peer-*.crt`

The rule warns if any certificate will expire within **30 days** and fails if any certificate has already expired.

## Prerequisites

- `openssl` must be available on the node.

## Impact

Expired or soon-to-expire node certificates can cause severe cluster disruptions:
- **Kubelet communication failure**: Expired kubelet client/server certificates prevent the node from communicating with the API server, causing the node to become `NotReady`.
- **etcd cluster instability**: Expired etcd serving or peer certificates can break etcd replication, potentially leading to data inconsistency or loss of quorum.
- **Workload disruption**: Nodes that lose API server connectivity will stop scheduling new pods and may evict running workloads.

## Root Cause

- **Automatic certificate rotation failure**: OpenShift automatically rotates kubelet and etcd certificates, but rotation can fail if the node is unable to reach the API server or if the certificate signing request (CSR) is not approved.
- **Cluster upgrade issues**: Failed or incomplete cluster upgrades may leave certificates in a stale state.
- **Clock skew**: Significant time drift between nodes can cause certificates to appear expired prematurely.
- **Long-running disconnected nodes**: Nodes that have been disconnected from the cluster for extended periods may miss certificate rotations.

## Diagnostics

Check the expiry date of node certificates using `openssl`:
```bash
openssl x509 -enddate -noout -in /var/lib/kubelet/pki/kubelet-client-current.pem
openssl x509 -enddate -noout -in /var/lib/kubelet/pki/kubelet-server-current.pem

ls /etc/kubernetes/static-pod-certs/secrets/etcd-all-certs/ 
openssl x509 -enddate -noout -in /etc/kubernetes/static-pod-certs/secrets/etcd-all-certs/etcd-serving-<node-name>.crt
```


Check for pending or denied CSRs:
```bash
oc get csr | grep -I pending
```


Verify node time synchronization:
```bash
timedatectl status
chronyc tracking
```


## Solution

1. **Approve pending CSRs** if certificate rotation requests are waiting:
```bash
oc get csr -o name | xargs oc adm certificate approve
```


2. **Force certificate rotation** by deleting the current kubelet certificates (kubelet will request new ones on restart):
On the affected node:
```bash
# Backup current certs
mv /var/lib/kubelet/pki/kubelet-client-current.pem /var/lib/kubelet/pki/kubelet-client-current.pem.bak
mv /var/lib/kubelet/pki/kubelet-server-current.pem /var/lib/kubelet/pki/kubelet-server-current.pem.bak

# Delete expired certs
rm /var/lib/kubelet/pki/kubelet-client-current.pem
rm /var/lib/kubelet/pki/kubelet-server-current.pem

# Restart kubelet service
systemctl restart kubelet
```


Then approve the new CSRs from the cluster.

3. **Fix clock skew** if time synchronization is the issue:
chronyc makestep
systemctl restart chronyd



4. For **etcd certificates**, follow the OpenShift documentation for manual etcd certificate rotation if automatic rotation has failed.

## Resources

- [OpenShift - Recovering from expired control plane certificates](https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-3-expired-certs.html)
- [OpenShift - Certificate types and descriptions](https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/security_and_compliance/certificate-types-and-descriptions)