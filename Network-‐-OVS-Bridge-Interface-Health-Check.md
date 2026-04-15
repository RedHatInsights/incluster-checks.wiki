## Description

This rule checks if OVS bridge interfaces are properly configured on OVN-Kubernetes nodes. It validates ALL bridges with physical ports, verifying that each bridge interface exists, is in UP state, and has a link-local IP address (169.254.x.x) assigned by OVN.

The rule supports multi-bridge setups and checks each bridge with physical ports. It fails if any bridge is DOWN or missing a link-local IP address. Different OVN deployments use different link-local subnets within the 169.254.0.0/16 range (both are valid configurations).

## Prerequisites

- OpenShift cluster with OVN-Kubernetes networking
- Open vSwitch installed and configured
- OVS bridge created
- Commands: `ovs-vsctl`, `ip`


## Impact

OVS bridge issues cause complete network failure:

### If Bridge is DOWN:
- **Total network loss** - No traffic can flow through node
- **Node isolation** - Node cannot communicate with cluster
- **All pods fail** - Pod networking completely broken
- **Node NotReady state** - Kubelet cannot reach API server
- **Cluster degradation** - Workloads cannot schedule on affected node

### If Bridge has No IP:
- **OVN not initialized** - OVN controller hasn't configured networking
- **Pod network unavailable** - Pods cannot get IP addresses
- **Inter-pod communication failure** - No pod-to-pod connectivity
- **Service networking broken** - Services unreachable

### If Bridge has Wrong IP Subnet:
- **OVN datapath broken** - Incorrect IP range for OVN operations
- **Routing failures** - Traffic cannot be properly forwarded
- **Encapsulation errors** - Geneve/VXLAN tunnels fail

## Root Cause

Common scenarios causing bridge issues:

- **Bridge link down** - OVS service stopped, bridge deleted or misconfigured, or NetworkManager connection inactive
- **Missing IP address** - OVN controller not running, ovn-kubernetes pods not started, or network operator failure
- **Wrong IP subnet** - Manual IP configuration on bridge or DHCP assigned non-link-local IP
- **OVS database corruption** - Database file corrupted, bridge configuration lost, or OVS upgrade issues

## Diagnostics

Check OVS bridge status and IP addressing:

```bash
# Check if OVS external bridge exists
ovs-vsctl list-br

# Check which ports are attached to the bridge
# Replace <bridge-name> with your bridge (typically br-ex)
ovs-vsctl list-ports <bridge-name>

# Check if ports are hardware-backed (physical port detection)
# Physical ports have /sys/class/net/{interface}/device
ls /sys/class/net/<port-name>/device

# Check bridge link state (should be UP for all bridges with physical ports)
ip link show <bridge-name>

# Check bridge IP addressing (should have 169.254.x.x link-local IP)
ip addr show <bridge-name> | grep inet
```

The bridge should exist, have physical ports attached, be UP, and have a link-local IP address in the 169.254.0.0/16 range.

## Resources

- [Red Hat KB Article 7105697 - OVS configuration failed to start after reboot](https://access.redhat.com/solutions/7105697)
- [Red Hat KB Article 5786581 - OVS/OVN Fails to start in OpenShift 4](https://access.redhat.com/solutions/5786581)
- [Red Hat KB Article 6997922 - br-ex interface is gone after node reboot](https://access.redhat.com/solutions/6997922)
- [Open vSwitch - Configuration FAQ](https://docs.openvswitch.org/en/latest/faq/configuration/)
- [OpenShift - OVN-Kubernetes network provider](https://docs.openshift.com/container-platform/latest/networking/ovn_kubernetes_network_provider/about-ovn-kubernetes.html)
- [OpenShift - Cluster Network Operator](https://docs.openshift.com/container-platform/latest/networking/cluster-network-operator.html)
