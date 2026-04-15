## Description

This rule checks if OVS interface and port connection types exist in NetworkManager on OVN-Kubernetes nodes. It verifies that NetworkManager has connections with types `ovs-interface` (OVS bridge interface) and `ovs-port` (OVS port)

## Prerequisites

- OpenShift cluster with OVN-Kubernetes networking
- NetworkManager managing network interfaces
- Open vSwitch installed
- Command: `nmcli`


## Impact

Missing OVS interface or port connections in NetworkManager can cause:

- **Network failure after reboot** - OVS interfaces don't start automatically
- **OVN-Kubernetes initialization failure** - OVN cannot configure networking
- **Node network isolation** - Node loses cluster network connectivity
- **Pod communication failure** - Pods cannot communicate with other pods
- **Node NotReady state** - Kubelet cannot connect to API server

This is a critical configuration issue that prevents proper OVN-Kubernetes operation.

## Root Cause

Common scenarios causing missing OVS NetworkManager connections:

- **Manual connection deletion** - Administrator accidentally deleted NetworkManager profiles
- **Installation failure** - OVN-Kubernetes installation did not complete successfully or NetworkManager profiles not created
- **NetworkManager configuration loss** - Directory corrupted, filesystem issues, or manual editing caused parse errors
- **Upgrade issues** - Cluster upgrade failed to preserve OVS NetworkManager profiles or incomplete migration

## Diagnostics

Check NetworkManager for OVS connection types:

```bash
# List all connection types
nmcli -t -f TYPE connection show

# Show all connections to find ovs-interface and ovs-port types
nmcli connection show | grep ovs
```

The output should include both `ovs-interface` and `ovs-port` connection types.

## Resources

- [Red Hat KB Article 7105697 - OVS configuration failed to start after reboot](https://access.redhat.com/solutions/7105697)
- [Red Hat KB Article 5786581 - OVS/OVN Fails to start in OpenShift 4](https://access.redhat.com/solutions/5786581)
- [OpenShift - OVN-Kubernetes network provider](https://docs.openshift.com/container-platform/latest/networking/ovn_kubernetes_network_provider/about-ovn-kubernetes.html)
- [nmstate - NodeNetworkConfigurationPolicy](https://nmstate.io/)
- [NetworkManager - nmcli reference](https://networkmanager.dev/docs/api/latest/nmcli.html)
