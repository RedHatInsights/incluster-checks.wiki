ETCD rules covers:
- Check etcd exists and is reachable
- Check if there are any alarms on etcd
- Check if there are at least 3 etcd members
- Check if etcd has a leader
- Check etcd health with curl :2379/health
- Write data to etcd and read it back
- Check etcd wal_fsync_duration_seconds with curl :2379/metrics
- Check etcd backend_commit_duration with curl :2379/metrics