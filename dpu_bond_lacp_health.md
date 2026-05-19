## dpu_bond_lacp_health                                                                                                                                                                                              
                                                                                                                                                                                                                       
Verifies that LACP (802.3ad) bond interfaces on DPU-enabled nodes are fully negotiated and all slave ports are active.
                                                                                                                                                                                                                       
## What it checks                                                                                                                                                                                                    
                                                                                                                                                                                                                       
- All slave interfaces have MII Status `up`                                                                                                                                                                          
- All slaves share the same aggregator ID (LACP fully negotiated with the switch)                                                                                                                                    
- No actor or partner churn state on any slave            
- No slaves with missing aggregator ID                                                                                                                                                                               
- At least 2 slave ports present in the bond
                                                                                                                                                                                                                       
## Why it matters                                                                                                                                                                                                    
                                                                                                                                                                                                                       
On OpenShift clusters with NVIDIA BlueField-3 DPUs, worker nodes use an LACP bond across the two DPU ports as the primary network uplink.
A degraded bond - where one port goes down, LACP negotiation fails, or ports land in different aggregators — causes traffic to flow through a single port, silently halving available bandwidth. The node remains `Ready` in Kubernetes with no visible error.                                    
                                                                                                                                                                                                                       
## Suggested fix                                                                                                                                                                                                     
                                                            
- Check physical cable connections on the affected server and switch ports                                                                                                                                           
- Verify switch-side LACP configuration (port channel, LACP mode, LACP rate)                                                                                                                                         
- Inspect bond state: `cat /proc/net/bonding/bond0`
- Restart bonding if needed: `ip link set bond0 down && ip link set bond0 up`                                                                                                                                        
                                                            
## Profile                                                                                                                                                                                                           
                                                                                                                                                                                                                       
This check runs only with `--profile=gpu`.                                                                                                                                                                           
                                                                                                                                                                                                                   Then create a second wiki page ovn_geneve_tunnel_local_ip with:                                                                                                                                                      
                                                                                                                                                                                                                       
## ovn_geneve_tunnel_local_ip
                                                                                                                                                                                                                         Verifies that OVN Geneve tunnel local_ip values match the node's primary IP address.
                                                                                                                                                                                                                       
## What it checks                                                                                                                                                                                                    
                                                                                                                                                                                                                       
- Reads `ovs-vsctl show` and extracts `local_ip` from all Geneve tunnel interfaces                                                                                                                                   
- Compares the local_ip against the node's configured primary IP from `/run/nodeip-configuration/primary-ip`                                                                                                         
- Detects inconsistent local_ip values across tunnels     
                                                                                                                                                                                                                       
## Why it matters                                         
                                                                                                                                                                                                                       
OVN programs Geneve tunnels between nodes using each node's IP as the `local_ip`. If the node's IP changes (e.g. during interface migration or reconfiguration) without an OVN restart, the tunnels retain the old local_ip.
This causes silent inter-node pod connectivity loss while the node remains `Ready`.                                                                                                                        
                                                                                                                                                                                                                       
## Suggested fix                                                                                                                                                                                                     
  
- Restart the ovnkube-node pod on the affected node:                                                                                                                                                                 
  `oc delete pod -n openshift-ovn-kubernetes -l app=ovnkube-node --field-selector spec.nodeName=<node>`
- Verify the node's primary IP matches what OVN expects:
  `cat /run/nodeip-configuration/primary-ip`                                                                                                                                                                         
  `ovs-vsctl show | grep local_ip`      
                                                                                                                                                                                                                       
## Profile                                                                                                                                                                                                           
                                                                                                                                                                                                                       
This check runs only with `--profile=gpu`.                                                                                                                                                                           