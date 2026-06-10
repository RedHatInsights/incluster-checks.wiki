## Description

This validation rule verifies that the Fence Agents Remediation (FAR) controller manager deployment has the correct number of replicas configured for high availability.

The FAR operator provides automatic node fencing and recovery capabilities in OpenShift clusters. The controller manager uses a leader election mechanism to ensure only one replica is actively managing resources at a time, while the second replica provides failover capability.

**Validation checks:**
- FAR controller deployment has exactly **2 replicas** configured (`spec.replicas`)
- All configured replicas are **ready** (`status.readyReplicas`)

**Severity:** FAILED if replica count is incorrect

**Not Applicable:** This check is automatically skipped on Single Node OpenShift (SNO) clusters, where only 1 replica is supported.

## Prerequisites

- Access to OpenShift cluster with appropriate permissions
- The `oc` command-line tool configured and authenticated
- FAR (Fence Agents Remediation) operator must be installed via Operator Lifecycle Manager (OLM)
- Cluster must be multi-node (check skipped on SNO)

## Impact

If the FAR controller does not have 2 replicas:

- **No automatic failover**: If the single controller pod fails, there's no standby replica to take over immediately
- **Service disruption**: Node fencing and remediation capabilities may be unavailable during pod restarts
- **Increased downtime risk**: Manual intervention required to restore service if the controller becomes unavailable
- **Reduced reliability**: Violates high availability best practices for production clusters

## Root Cause

Common scenarios leading to incorrect replica count:

- **Manual scaling**: Deployment was manually scaled down to 1 replica
- **Resource constraints**: Cluster lacks resources (CPU/memory) to schedule 2 replicas
- **Custom configuration**: FAR operator installation was customized with non-standard replica count
- **Upgrade issues**: Replica count changed during operator upgrade
- **Node affinity conflicts**: Pod placement constraints prevent scheduling second replica
- **Recent installation**: Operator still starting up and second replica hasn't started yet

## Diagnostics

### 1. Check FAR Deployment Status

```bash
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
Expected output should show READY: 2/2

2. Check Deployment Replica Configuration

oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability -o jsonpath='{.spec.replicas}'
Should return: 2

3. Check Ready Replicas

oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability -o jsonpath='{.status.readyReplicas}'
Should return: 2

4. Check Pod Status

oc get pods -n openshift-workload-availability -l control-plane=controller-manager
Should show 2 pods in Running state with all containers ready.

5. Check for Resource Issues

oc describe deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
Look for events indicating scheduling failures or resource constraints.

6. Verify Cluster Topology (check if SNO)

oc get infrastructure cluster -o jsonpath='{.status.controlPlaneTopology}'
If output is SingleReplica, this is SNO and the check is not applicable.

Solution
If Deployment is Scaled to 1 Replica
Scale the deployment back to 2 replicas:


oc scale deployment fence-agents-remediation-controller-manager -n openshift-workload-availability --replicas=2
If Second Replica is Not Ready
Check pod status and events:


oc get pods -n openshift-workload-availability -l control-plane=controller-manager
oc describe pod <pod-name> -n openshift-workload-availability
Common fixes:

Pending state: Check node resources and scheduling constraints
ImagePullBackOff: Verify image registry access and credentials
CrashLoopBackOff: Check pod logs for application errors
If Resource Constraints Exist
Check cluster capacity:


oc adm top nodes
oc describe nodes | grep -A 5 "Allocated resources"
If resources are insufficient:

Free up resources by scaling down non-critical workloads
Add more worker nodes to the cluster
Adjust resource requests for FAR controller
If Deployment Configuration is Modified
Check if the deployment has been manually edited:


oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability -o yaml
To restore default configuration, you may need to:

Delete the deployment (it will be recreated by the operator)
Restart the FAR operator pod to trigger reconciliation

oc delete pod -n openshift-workload-availability -l control-plane=controller-manager
Verify the Fix
After applying fixes, verify the deployment is healthy:


# Check replica count
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability

# Check pod status
oc get pods -n openshift-workload-availability -l control-plane=controller-manager

# Verify all replicas are ready
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability -o jsonpath='Spec: {.spec.replicas}, Ready: {.status.readyReplicas}{"\n"}'
Expected output: Spec: 2, Ready: 2
```


## Resources
-[Fence Agents Remediation Operator Documentation](https://github.com/medik8s/fence-agents-remediation)
-[OpenShift Workload Availability Documentation](https://docs.openshift.com/container-platform/latest/nodes/pods/nodes-pods-priority.html)
-[Kubernetes Deployment Documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
-[Leader Election in Kubernetes](https://kubernetes.io/blog/2016/01/simple-leader-election-with-kubernetes/)