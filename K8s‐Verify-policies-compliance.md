# K8s - Verify all policies are in compliant state

## Description
This rule validates that all Advanced  Clusters Management (ACM) policies across all namespaces are in a compliant state. ACM policies are used to enforce governance, security, and configuration standards across managed clusters in a multi-cluster environment.

## Prerequisites
- OpenShift cluster with Red Hat Advanced Cluster Management (RHACM)
- Access to the cluster with permissions to list policies across all namespaces
- The `oc` command-line tool configured and authenticated
- At least one managed cluster registered with the hub cluster

## Impact 
Non-compliant policies can lead to:
- **Security vulnerabilities**: Security policies not enforced across clusters
- **Configuration drift**: Clusters deviating from desired state and standards
- **Audit failures**: Failing compliance audits and assessments
- **Resource mismanagement**: Resource limits and quotas not enforced properly
- **Certificate expiration**: Certificate management policies failing, risking service disruptions
- **SLA violations**: Service level agreements compromised due to non-compliant configurations

## Root Cause
Common scenarios that may cause policies to become non-compliant include:

1. **Policy definition issues**
   - Incorrectly defined policy templates
   - Unrealistic or impossible policy requirements
   - Policy conflicts or contradictions
   - Missing dependencies in policy definitions
   - Syntax errors in policy YAML

2. **Managed cluster issues**
   - Managed cluster offline or unreachable
   - Network connectivity problems between hub and managed clusters
   - Managed cluster agent (klusterlet) not running
   - Insufficient permissions on managed cluster
   - Managed cluster resources not available

3. **Resource conflicts**
   - Existing resources conflicting with policy requirements
   - Manual changes overriding policy-created resources
   - Other operators or controllers making conflicting changes
   - Resource quotas preventing policy enforcement

4. **Configuration errors**
   - Incorrect namespace or cluster selectors
   - PlacementRule/PlacementBinding misconfiguration
   - Policy targeting wrong clusters
   - remediationAction set incorrectly (inform vs enforce)

5. **Dependency failures**
   - Required CRDs not installed on managed cluster
   - Required operators not running
   - Prerequisites not met for policy enforcement
   - Storage or other infrastructure not available

6. **Certificate or authentication issues**
   - Expired certificates preventing policy sync
   - Authentication failures between hub and managed clusters
   - RBAC restrictions blocking policy application

## Diagnostics

### 1. Identify non-compliant policies
```bash
# List all policies with their compliance status
oc get policies.policy.open-cluster-management.io --all-namespaces

# Get detailed non-compliant policies
oc get policies.policy.open-cluster-management.io --all-namespaces -o json | jq '.items[] | select(.status.compliant != "Compliant") | {namespace: .metadata.namespace, name: .metadata.name, compliant: .status.compliant, details: .status}'
```

### 2. Describe the non-compliant policy
```bash
# Replace <namespace> and <policy-name> with actual values
oc describe policy <policy-name> -n <namespace>
```
Look for:
- Compliance state and reason
- Placement information
- Status conditions
- Related objects
- Events

### 3. Check policy details and violations
```bash
# Get full policy specification
oc get policy <policy-name> -n <namespace> -o yaml

# Check which clusters are non-compliant
oc get policy <policy-name> -n <namespace> -o jsonpath='{.status.status[*].clustername}'

# Get detailed status per cluster
oc get policy <policy-name> -n <namespace> -o jsonpath='{.status.status}' | jq
```

### 4. Check placement rules and bindings
```bash
# List placement rules
oc get placementrule -n <namespace>

# Check if policy is bound to a placement
oc get placementbinding -n <namespace>

# Describe placement rule to see which clusters are selected
oc describe placementrule <placement-rule-name> -n <namespace>
```

### 5. Verify managed cluster status
```bash
# List all managed clusters and their status
oc get managedclusters

# Describe specific managed cluster
oc describe managedcluster <cluster-name>

# Check if cluster is available
oc get managedcluster <cluster-name> -o jsonpath='{.status.conditions[?(@.type=="ManagedClusterConditionAvailable")]}'
```

### 6. Check policy templates
```bash
# View the policy templates defined in the policy
oc get policy <policy-name> -n <namespace> -o jsonpath='{.spec.policy-templates}' | jq

# Check if ConfigurationPolicy exists
oc get configurationpolicy -n <managed-cluster-namespace>

# Describe configuration policy
oc describe configurationpolicy -n <managed-cluster-namespace>
```

### 7. Check policy on managed cluster (if accessible)
```bash
# Switch context to managed cluster
oc config use-context <managed-cluster-context>

# Check if the policy namespace exists
oc get namespace <policy-namespace>

# Look for replicated policy
oc get policy -n <policy-namespace>

# Check for policy violations in events
oc get events -n <policy-namespace> --sort-by='.lastTimestamp'

# Switch back to hub cluster
oc config use-context <hub-cluster-context>
```

## Solution

### General troubleshooting steps:

1. **For policy definition issues**:
   ```bash
   # Review policy YAML for errors
   oc get policy <policy-name> -n <namespace> -o yaml
   
   # Validate policy template syntax
   oc get policy <policy-name> -n <namespace> -o jsonpath='{.spec.policy-templates}' | jq
   
   # Edit policy to fix issues
   oc edit policy <policy-name> -n <namespace>
   
   # Check policy status after edit
   oc get policy <policy-name> -n <namespace> -o jsonpath='{.status.compliant}'
   ```

2. **For managed cluster connectivity issues**:
   ```bash
   # Check managed cluster status
   oc get managedclusters
   
   # Look for clusters that are not available
   oc get managedclusters -o json | jq '.items[] | select(.status.conditions[] | select(.type=="ManagedClusterConditionAvailable" and .status!="True")) | .metadata.name'
   
   # Check klusterlet status on managed cluster
   oc config use-context <managed-cluster-context>
   oc get pods -n open-cluster-management-agent
   
   # Restart klusterlet if needed
   oc delete pod -n open-cluster-management-agent -l app=klusterlet
   ```

3. **For placement rule issues**:
   ```bash
   # Check placement rule configuration
   oc get placementrule <placement-rule-name> -n <namespace> -o yaml
   
   # Verify cluster selectors match your clusters
   oc get managedclusters --show-labels
   
   # Update placement rule if needed
   oc edit placementrule <placement-rule-name> -n <namespace>
   
   # Verify placement binding
   oc get placementbinding -n <namespace> -o yaml
   ```

4. **For enforce vs inform mode**:
   ```bash
   # Check remediation action
   oc get policy <policy-name> -n <namespace> -o jsonpath='{.spec.remediationAction}'
   
   # If set to "inform", policy won't auto-remediate
   # Change to "enforce" to auto-remediate
   oc patch policy <policy-name> -n <namespace> -p '{"spec":{"remediationAction":"enforce"}}' --type=merge
   
   # Or set to "inform" if you want manual remediation
   oc patch policy <policy-name> -n <namespace> -p '{"spec":{"remediationAction":"inform"}}' --type=merge
   ```

5. **For resource conflicts on managed cluster**:
   ```bash
   # Access the managed cluster
   oc config use-context <managed-cluster-context>
   
   # Check for conflicting resources
   oc get <resource-type> -n <namespace>
   
   # Review the conflicting resource
   oc describe <resource-type> <resource-name> -n <namespace>
   
   # Remove or modify conflicting resource if appropriate
   oc delete <resource-type> <resource-name> -n <namespace>
   
   # Or edit to align with policy
   oc edit <resource-type> <resource-name> -n <namespace>
   ```

6. **For timing/synchronization issues**:
   ```bash
   # Force policy re-evaluation by adding an annotation
   oc annotate policy <policy-name> -n <namespace> policy.open-cluster-management.io/trigger-update="$(date +%s)"
   
   # Wait for policy to propagate (usually 10-20 seconds)
   sleep 20
   
   # Check compliance status
   oc get policy <policy-name> -n <namespace>
   ```

7. **For missing dependencies**:
   ```bash
   # Check if required CRDs exist on managed cluster
   oc config use-context <managed-cluster-context>
   oc get crd | grep <required-crd>
   
   # Check if required operators are running
   oc get pods -n <operator-namespace>
   
   # Install missing prerequisites if needed
   oc apply -f <prerequisite-manifest.yaml>
   ```

8. **For certificate or authentication issues**:
   ```bash
   # Check managed cluster certificate status
   oc get managedclusters <cluster-name> -o jsonpath='{.status.conditions[?(@.type=="ManagedClusterCertificateRotated")]}'
   
   # Force certificate refresh
   oc delete secret -n <cluster-name> <cluster-name>-cluster-secret
   
   # Re-import managed cluster if needed
   oc delete managedcluster <cluster-name>
   # Then re-import through ACM console or CLI
   ```

9. **For capacity issues on managed cluster**:
   ```bash
   # Access managed cluster
   oc config use-context <managed-cluster-context>
   
   # Check node capacity
   oc adm top nodes
   
   # Check resource quotas
   oc describe resourcequota -n <namespace>
   
   # Free up resources or increase capacity as needed
   ```

### Manual remediation workflow:
```bash
# For policies in "inform" mode that require manual fixes:

# 1. Identify what the policy expects
oc get policy <policy-name> -n <namespace> -o yaml

# 2. Access the managed cluster
oc config use-context <managed-cluster-context>

# 3. Apply the required changes manually
oc apply -f <compliant-resource.yaml>

# 4. Return to hub cluster
oc config use-context <hub-cluster-context>

# 5. Verify compliance (may take 10-20 seconds)
oc get policy <policy-name> -n <namespace>
```

### Disable problematic policy temporarily:
```bash
# If a policy is blocking operations, disable it temporarily
oc patch policy <policy-name> -n <namespace> -p '{"spec":{"disabled":true}}' --type=merge

# Re-enable when ready
oc patch policy <policy-name> -n <namespace> -p '{"spec":{"disabled":false}}' --type=merge
```

### Verify the fix:
```bash
# Check policy compliance status
oc get policy <policy-name> -n <namespace>

# Should show: COMPLIANT in the status

# Get detailed compliance per cluster
oc get policy <policy-name> -n <namespace> -o jsonpath='{.status.status}' | jq

# Verify all policies are compliant
oc get policies.policy.open-cluster-management.io --all-namespaces | grep -v Compliant

# Check overall policy summary
oc get policies.policy.open-cluster-management.io --all-namespaces -o json | jq '[.items[] | .status.compliant] | group_by(.) | map({status: .[0], count: length})'
```

## Resources
- [Red Hat Advanced Cluster Management - Governance](https://access.redhat.com/documentation/en-us/red_hat_advanced_cluster_management_for_kubernetes/2.11/html/governance/governance)
- [Troubleshooting Policy Framework](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16/html/troubleshooting/troubleshooting)