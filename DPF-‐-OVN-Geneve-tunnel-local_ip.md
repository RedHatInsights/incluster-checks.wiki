## Description
                                                                                                                                                                                          
Verifies that OVN Geneve tunnel local_ip values match the node's primary IP address. Applies to OpenShift clusters with NVIDIA BlueField-3 DPUs running DPF (DPU Platform Framework).   
                                                                                                                                                                                          
## Prerequisites                                                                                                                                                                        
                                         
- OVS must be running on the node                                                                                                                                                       
- Geneve tunnels must be configured (standard OVN-Kubernetes deployment)
- Run with: --profile=dpf                                                                                                                                                               
                                         
## Impact                                                                                                                                                                               
                                         
A stale local_ip in Geneve tunnels causes silent inter-node pod connectivity loss. Pods on the affected node cannot communicate with pods on other nodes. The node remains Ready in Kubernetes with no visible error, making this very difficult to diagnose without targeted inspection.
                                                                                                                                                                                          
## Root Cause                          

OVN programs Geneve tunnels using each node's IP as the local_ip. If the node's primary IP changes (e.g. during interface migration, NIC replacement, or network reconfiguration) without restarting the OVN controller, the tunnels retain the old local_ip.
                                                                                                                                                                                          
## Diagnostics                         

Check the node's current primary IP:                                                                                                                                                    

cat /run/nodeip-configuration/primary-ip                                                                                                                                                
                                         
Check the local_ip in Geneve tunnels:                                                                                                                                                   
                                         
ovs-vsctl show | grep local_ip                                                                                                                                                          
  
Compare the two values. They must match.                                                                                                                                                
                                         
## Solution                                                                                                                                                                             
  
Restart the ovnkube-node pod on the affected node to trigger OVN reconfiguration:                                                                                                       
                                         
oc delete pod -n openshift-ovn-kubernetes -l app=ovnkube-node --field-selector spec.nodeName=<node>                                                                                     
                                         
Verify the fix:                                                                                                                                                                         
                                         
ovs-vsctl show | grep local_ip

## Resources

- OVN-Kubernetes documentation                                                                                                                                                          
- OpenShift networking documentation