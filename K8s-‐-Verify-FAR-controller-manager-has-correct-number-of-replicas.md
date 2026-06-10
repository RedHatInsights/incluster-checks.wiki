This rule verifies that the Fence Agents Remediation (FAR) controller manager deployment has the correct number of replicas running.

**What it checks:**
- FAR controller deployment has 2 replicas configured (`spec.replicas = 2`)
- All 2 replicas are ready and running (`status.readyReplicas = 2`)

**Why it matters:**
FAR uses 2 replicas for high availability with leader election. When one pod fails or is evicted, the other automatically takes over as leader, ensuring continuous node fencing and remediation capabilities without downtime.

**Severity:** Critical

**Skipped on:** Single Node OpenShift (SNO) clusters - SNO only supports 1 replica

---

# Prerequisites

- OpenShift cluster with FAR operator installed
- Access to `oc` command-line tool
- Sufficient permissions to view deployments in `openshift-workload-availability` namespace

---

# Impact

**If this check fails:**

1. **Insufficient replicas (< 2):**
   - Single point of failure - if the only running pod fails, FAR stops working
   - No automatic failover during pod restarts or node failures
   - Delayed or missed node remediation during hardware failures

2. **Too many replicas (> 2):**
   - Unnecessary resource consumption
   - Potential leader election issues

**Result:** Cluster nodes may not be automatically fenced and remediated during hardware failures, leading to workload disruptions.

---

# Root Cause

**Common reasons for incorrect replica count:**

1. **Insufficient cluster resources:**
   - Not enough CPU or memory to schedule all replicas
   - Node resource pressure preventing pod scheduling

2. **Manual deployment modification:**
   - Someone manually scaled the deployment
   - Incorrect operator configuration

3. **Pod startup failures:**
   - Image pull errors
   - Container crash loops
   - Failed health checks

4. **Node scheduling constraints:**
   - Pod anti-affinity rules preventing scheduling
   - Taints and tolerations misconfigurations
   - Insufficient nodes matching pod requirements

---

# Diagnostics

## Step 1: Check deployment status

```bash
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
```

Expected output:

```
NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
fence-agents-remediation-controller-manager     2/2     2            2           30d
```

## Step 2: Check pod status

```bash
oc get pods -n openshift-workload-availability -l app.kubernetes.io/name=fence-agents-remediation-operator
```

Expected output: Should show 2 pods in Running state with 1/1 Ready

## Step 3: Describe deployment for details

```bash
oc describe deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
```

Look for:
- **Replicas:** field - should show "2 desired | 2 updated | 2 total | 2 available"
- **Conditions:** - all should be True
- **Events:** - check for any errors or warnings

## Step 4: Check pod events if replicas are not ready

```bash
oc get events -n openshift-workload-availability --sort-by='.lastTimestamp' | grep -i fence-agents
```

Look for errors related to scheduling, image pulling, or container startup.

## Step 5: Check pod logs if pods are crash-looping

```bash
# List pods
oc get pods -n openshift-workload-availability | grep fence-agents-remediation-controller-manager

# Check logs (replace POD_NAME with actual pod name)
oc logs POD_NAME -n openshift-workload-availability -c manager
```

---

# Solution

## Scenario 1: Replicas pending (not enough resources)

Check node resources:

```bash
oc adm top nodes
```

Solution: Free up resources or add more nodes to the cluster

## Scenario 2: Replicas not scheduled (node constraints)

Check pod scheduling issues:

```bash
oc describe pod POD_NAME -n openshift-workload-availability
```

Solution:
- Remove unnecessary taints from nodes
- Adjust pod anti-affinity rules if needed
- Ensure nodes have appropriate labels

## Scenario 3: Pods crash-looping

Check pod logs for errors:

```bash
oc logs POD_NAME -n openshift-workload-availability -c manager
```

Solution:
- Fix configuration issues causing crashes
- Ensure required secrets/configmaps exist
- Check RBAC permissions

## Scenario 4: Deployment manually modified

Reset to correct replica count:

```bash
oc scale deployment fence-agents-remediation-controller-manager --replicas=2 -n openshift-workload-availability
```

Verify:

```bash
oc get deployment fence-agents-remediation-controller-manager -n openshift-workload-availability
```

Wait a few moments and verify both replicas become ready.

---

# Resources

- [Fence Agents Remediation Operator Documentation](https://docs.openshift.com/container-platform/latest/nodes/nodes/eco-fence-agents-remediation-operator.html)
- [Red Hat Workload Availability Documentation](https://docs.redhat.com/en/documentation/workload_availability_for_red_hat_openshift/)
- [FAR GitHub Repository](https://github.com/medik8s/fence-agents-remediation)
- [Understanding Operator Deployment Replicas](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#replicas)