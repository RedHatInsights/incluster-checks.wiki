# K8s ‐ Verify MDR Operator Health

## Description

This rule validates the health of the Machine Deletion Remediation (MDR) operator on OpenShift clusters. MDR, part of Red Hat Workload Availability (RHWA), delivers "automated machine deletion remediation for unhealthy nodes."

The rule checks:
1. MDR operator installation via Subscription (package: `openshift-workload-availability`)
2. All pods in the `openshift-workload-availability` namespace are Running with ready containers

## Prerequisites

- OpenShift cluster access with operator subscription and pod listing permissions
- Configured `oc` command-line tool with authentication
- MDR operator installed via Operator Lifecycle Manager (OLM)

If no MDR subscription exists, the rule is marked Not Applicable.

## Impact

Unhealthy MDR operator pods prevent:
- Automatic remediation of unhealthy nodes
- Node Health Check (NHC) template remediation actions
- Cluster recovery without manual intervention
- Workload rescheduling on failed nodes
- Automated node replacement during maintenance

## Root Cause

Common causes include:
- Recent operator installation (pods still starting)
- Resource constraints preventing pod scheduling
- Image pull failures from network/registry issues
- Operator deployment misconfiguration
- Cluster upgrade disruptions
- Insufficient service account permissions
- API server connectivity problems

## Diagnostics

**Check subscription:**
oc get subscriptions.operators.coreos.com --all-namespaces | grep openshift-workload-availability



**Check pod status:**
oc get pods -n openshift-workload-availability



**Describe problematic pods:**
oc describe pod <pod-name> -n openshift-workload-availability



**View operator logs:**
oc logs -n openshift-workload-availability deployment/machine-deletion-remediation-controller-manager



**Check custom resources:**
oc get machinedeletionremediation --all-namespaces
oc get machinedeletionremediationtemplate --all-namespaces



**Verify Machine API:**
oc get machines -n openshift-machine-api
oc auth can-i delete machines --as=system:serviceaccount:openshift-workload-availability:machine-deletion-remediation-controller-manager



## Solutions

**For Pending pods:**
- Check node resources: `oc adm top nodes`
- Identify taints: `oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints`

**For crash-looping pods:**
- Review events: `oc get events -n openshift-workload-availability --sort-by='.lastTimestamp'`
- Check logs: `oc logs -n openshift-workload-availability <pod-name> --previous`

**For image pull errors:**
- Verify catalog source: `oc get catalogsource -n openshift-marketplace`

**Reinstall operator:**
oc delete subscription openshift-workload-availability -n openshift-workload-availability
oc delete csv -n openshift-workload-availability --all



**Verify resolution:**
oc get pods -n openshift-workload-availability
oc get machinedeletionremediationtemplate --all-namespaces
```

## Resources

- [Red Hat Workload Availability Documentation](https://docs.redhat.com/en/documentation/workload_availability_for_red_hat_openshift/23.3/html/remediation_fencing_and_maintenance/machine-deletion-remediation-operator-remediate-nodes)
- [MDR Operator GitHub Repository](https://github.com/medik8s/machine-deletion-remediation)
- [Node Health Check Operator](https://github.com/medik8s/node-healthcheck-operator)
- [OpenShift Machine API Documentation](https://docs.openshift.com/container-platform/latest/machine_management/index.html)
