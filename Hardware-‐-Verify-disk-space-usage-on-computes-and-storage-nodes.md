## Description

This rule monitors disk space usage on all OpenShift nodes and validates that filesystems do not exceed capacity thresholds. It excludes pseudo-filesystems (tmpfs, overlay, composefs, etc.) and only monitors real storage devices.

The rule returns WARNING when any filesystem exceeds 80% usage and FAILED when usage exceeds 90%. Each failure message includes the device name, mount point, current usage percentage, and applicable threshold.

## Prerequisites

- Command: `df`

## Impact

Insufficient disk space on OpenShift nodes causes critical cluster issues:

- **Pod eviction and scheduling failures** - Kubelet evicts pods when disk pressure occurs, preventing new pod scheduling
- **Container image pull failures** - Unable to download new images, blocking deployments and updates
- **etcd performance degradation** - Control plane nodes experience database write failures and cluster instability (especially critical)
- **Node NotReady status** - Nodes transition to NotReady when disk thresholds are exceeded
- **Log and metric collection failures** - Logging and monitoring systems cannot write data
- **Cluster upgrade failures** - Insufficient space prevents upgrade processes from completing

**Red Hat minimum disk space requirements:**

- **Standard nodes**: 120GB minimum for root filesystem
- **Azure control plane nodes**: 1024GB recommended
- **Worker nodes on ARO**: 128GB default for operating system disk

**Performance recommendations:**

- Use NVMe or SSD storage for better I/O performance
- Separate disks for container storage when possible
- Monitor disk I/O and latency, not just capacity

## Root Cause

Common causes of high disk usage on OpenShift nodes:

- **Container images** - Accumulated unused images (most common)
- **Container logs** - Large or rotated logs in /var/log/containers
- **Journal logs** - systemd journal logs in /var/log/journal
- **Temporary files** - Build artifacts, cache files
- **Pod volumes** - PersistentVolumes or emptyDir consuming space
- **Core dumps** - Application crashes leaving core dump files
- **Package cache** - OS package manager cache

## Diagnostics

Check disk space usage and identify what's consuming space:

```bash
# Check overall disk usage (same command the rule uses)
oc debug node/<node-name> -- chroot /host df -hT -x tmpfs -x devtmpfs -x overlay -x composefs -x efivarfs -x squashfs -x iso9660

# Identify what's consuming space
oc debug node/<node-name> -- chroot /host du -sh /var/* | sort -h

# Check container storage specifically
oc debug node/<node-name> -- chroot /host du -sh /var/lib/containers

# Check journal logs size
oc debug node/<node-name> -- chroot /host journalctl --disk-usage

# List container images on node
oc debug node/<node-name> -- chroot /host crictl images

# Check pod storage usage
oc debug node/<node-name> -- chroot /host crictl stats
```

**Expected result:** Usage should be below 80% for WARNING threshold and 90% for CRITICAL threshold.

**Threshold behavior:**

- **Warning (80%)**: Rule returns WARNING status
- **Critical (90%)**: Rule returns FAILED status
- Node automatically triggers **image garbage collection at 85%** (imageGCHighThresholdPercent)
- Image GC stops when usage drops to **80%** (imageGCLowThresholdPercent)

## Solution

### Understanding Automatic Garbage Collection

OpenShift automatically manages disk space through garbage collection:

**Image Garbage Collection:**

- Automatically triggered when disk usage reaches **85%** (imageGCHighThresholdPercent)
- Stops removing images when usage drops to **80%** (imageGCLowThresholdPercent)
- Runs every 5 minutes on each node independently
- Only removes images not used by any container
- Deletes oldest images first until threshold met

**Container Garbage Collection:**

- Removes terminated containers automatically
- Helps free up disk space from stopped containers

**Note:** If you see usage between 80-85%, automatic garbage collection should kick in soon. Monitor for a few cycles before manual intervention.

### Immediate Actions

If disk usage is above 80% and not decreasing:

1. **Verify garbage collection is enabled**

   ```bash
   # Check kubelet configuration for GC settings
   oc debug node/<node-name> -- chroot /host cat /etc/kubernetes/kubelet.conf
   ```

2. **Manually prune unused container images**

   ```bash
   # From cluster admin (recommended)
   oc adm prune images --confirm
   
   # Or manually on specific node
   oc debug node/<node-name> -- chroot /host podman system prune -a
   ```

3. **Clean up old journal logs**

   ```bash
   # Vacuum logs older than 7 days
   oc debug node/<node-name> -- chroot /host journalctl --vacuum-time=7d
   
   # Or by size (keep only 500MB)
   oc debug node/<node-name> -- chroot /host journalctl --vacuum-size=500M
   ```

4. **Rotate and compress logs**

   ```bash
   # Check current log rotation settings
   oc debug node/<node-name> -- chroot /host cat /etc/logrotate.conf
   ```

### Long-term Solutions

For persistent disk space issues or nodes with limited disk capacity:

1. **Adjust garbage collection thresholds** (if nodes have limited disk)

   Create a KubeletConfig to lower thresholds:

   ```yaml
   apiVersion: machineconfiguration.openshift.io/v1
   kind: KubeletConfig
   metadata:
     name: disk-gc-config
   spec:
     machineConfigPoolSelector:
       matchLabels:
         pools.operator.machineconfiguration.openshift.io/worker: ""
     kubeletConfig:
       imageGCHighThresholdPercent: 70  # Start GC at 70% instead of 85%
       imageGCLowThresholdPercent: 60   # Stop GC at 60% instead of 80%
   ```

2. **Increase disk capacity**

   - Expand underlying storage (if VM or cloud)
   - Add additional volumes for container storage
   - Migrate to nodes with larger disks

3. **Optimize container images**

   - Use smaller base images
   - Implement image pruning policies
   - Clean up old image tags in registry

4. **Configure log retention**

   - Reduce journal log retention period
   - Configure container log rotation more aggressively
   - Ship logs to external logging system

5. **Set up proactive monitoring**

   - Set up Prometheus alerts for disk usage >75%
   - Monitor disk usage trends over time
   - Identify and address space-consuming pods/images regularly

### Verification

After cleanup, verify improvement:

```bash
# Check disk usage again
oc debug node/<node-name> -- chroot /host df -h /

# Verify garbage collection is working
oc debug node/<node-name> -- chroot /host crictl images | wc -l

# Re-run in-cluster check
in-cluster-checks --debug-rule "is_disk_space_sufficient"
```

**Expected results:**

- Disk usage should drop below 80% warning threshold
- CheckDiskUsage rule should return PASSED status
- Nodes should remain healthy with no evictions
- Monitor over time to ensure usage stays below 80%

### Prometheus Monitoring

Monitor disk space proactively with Prometheus metrics:

**Key metrics:**

- `node_filesystem_avail_bytes` - Available space on filesystem
- `node_filesystem_size_bytes` - Total filesystem size
- `kubelet_volume_stats_used_bytes` - PersistentVolume usage

**Example alert:**

```yaml
- alert: NodeFilesystemSpaceFillingUp
  expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes * 100 < 20)
  for: 1h
  labels:
    severity: warning
  annotations:
    summary: "Node filesystem space is filling up"
```

## Resources

- [Why is the minimum recommended size of disk for control plane nodes 1024 GB on Azure?](https://access.redhat.com/solutions/5970511)
- [System and environment requirements (OCP 3.11)](https://docs.redhat.com/en/documentation/openshift_container_platform/3.11/html/installing_clusters/install-config-install-prerequisites)
- [Recommended host practices (OCP 4.8)](https://docs.openshift.com/container-platform/4.8/scalability_and_performance/recommended-host-practices.html)
- [Free Disk Space Requirement during OpenShift Upgrade](https://access.redhat.com/solutions/3368551)
- [Image Garbage Collection in OpenShift](https://www.redhat.com/en/blog/image-garbage-collection-in-openshift)
- [How to set garbage collection in OpenShift](https://access.redhat.com/solutions/2045633)
- [Freeing node resources using garbage collection (OKD 4.18)](https://docs.okd.io/4.18/nodes/nodes/nodes-nodes-garbage-collection.html)
- [Garbage Collection (OCP 3.11)](https://docs.openshift.com/container-platform/3.11/admin_guide/garbage_collection.html)
- [OpenShift Tips: Clean up](https://openshift.tips/cleanup/)
