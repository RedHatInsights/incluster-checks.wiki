## Description                                                                                                                                                                          
                                                                                                                                                                                          
Verifies that LACP (802.3ad) bond interfaces on DPU-enabled nodes are fully negotiated and all slave ports are active. Applies to OpenShift clusters with NVIDIA BlueField-3 DPUs running DPF (DPU Platform Framework).                                                                                                                                                   
                                                                                                                                                                                          
## Prerequisites                                                                                                                                                                        
                                                                                                                                                                                          
- Nodes must be part of a DPF deployment with NVIDIA BlueField-3 DPUs                                                                                                                   
- Bond interfaces must be configured using 802.3ad (LACP) mode
- Run with: --profile=dpf                   
                                                                                                                                                                                          
## Impact                               
                                                                                                                                                                                          
A degraded LACP bond causes traffic to flow through a single DPU port, silently halving available bandwidth (e.g. from 400Gbps to 200Gbps). The node remains Ready in Kubernetes with no visible error. Pod-to-pod throughput degrades without any alerts.                                                                                                                      
                                                                                                                                                                                          
## Root Cause                                                                                                                                                                           
   
- Physical cable failure on one of the BF3 ports                                                                                                                                        
- Switch-side LACP misconfiguration (wrong port channel, LACP rate, or mode)
- LACP negotiation failure causing ports to land in different aggregators                                                                                                               
- Transient port flapping causing churn state                                                                                                                                           
                                                                                                                                                                                          
## Diagnostics                                                                                                                                                                          
                                                                                                                                                                                          
Inspect the bond state on the affected node:                                                                                                                                            
    
cat /proc/net/bonding/bond0                                                                                                                                                             
                                         
Check for:                                                                                                                                                                              
- MII Status: down on any slave interface
- Different Aggregator ID values across slaves (LACP not fully negotiated)                                                                                                              
- Actor Churn State or Partner Churn State not set to none                                                                                                                              
                                                                                                                                                                                          
## Solution                                                                                                                                                                             
                                                                                                                                                                                          
- Check physical cable connections on the affected server and switch ports                                                                                                              
- Verify switch-side LACP configuration (port channel, LACP mode, LACP rate)
- If churn is detected, check switch-side LACP configuration                                                                                                                            
- Restart bonding if needed: ip link set bond0 down && ip link set bond0 up                                                                                                             
                                                                                                                                                                                          
## Resources                                                                                                                                                                            
                                                                                                                                                                                          
- NVIDIA BlueField-3 documentation                                                                                                                                                      
- OpenShift DPF documentation          