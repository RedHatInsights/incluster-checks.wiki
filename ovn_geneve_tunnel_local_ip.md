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