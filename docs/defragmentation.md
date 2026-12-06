# Defragmenting Data
For dense Kubernetes clusters, `etcd` can suffer from poor performance if the keyspace grows too large and exceeds the space quota. Periodically maintain and defragment `etcd` to free up space in the data store. See details [here](https://etcd.io/docs/v3.5/op-guide/maintenance/).

Monitor Prometheus for `etcd` metrics and defragment it when required, otherwise, `etcd` can raise a cluster-wide alarm that puts the cluster into a maintenance mode accepting only key reads and deletes.

To keep track of defragmentation requirements, monitor these key metrics:

- `etcd_server_quota_backend_bytes`: which is the current quota limit
- `etcd_mvcc_db_total_size_in_use_in_bytes`: which indicates the actual database usage after a history compaction
- `etcd_mvcc_db_total_size_in_bytes`, which shows the database size, including free space waiting for defragmentation

You can also determine whether defragmentation is needed by checking the `etcd` database size in MB that will be freed by defragmentation with the PromQL expression:

- `(etcd_mvcc_db_total_size_in_bytes - etcd_mvcc_db_total_size_in_use_in_bytes)/1024/1024`

Defragmentation is an expensive operation, so it should be executed as infrequently as possible. On the other hand, it's also necessary to make sure any `etcd` member will not exceed the storage quota. The Kubernetes project recommends that when you perform defragmentation, you use a tool such as [etcd-defrag](https://github.com/ahrtr/etcd-defrag).

There are two ways to periodically defragment a `kamaji-etcd` instance:

- [Scheduled by Kamaji](#scheduled-defragmentation-with-kamaji), through the `DataStore` created by the chart: it's the recommended one, when the instance is used as a Kamaji `DataStore`.
- [With the `defrag.sh` script](#scheduled-defragmentation-with-the-defragsh-script), creating a `CronJob` on its own: it fits a standalone instance, or a Kamaji release not supporting the `DataStore` defragmentation.

## Scheduled defragmentation with Kamaji

Kamaji can periodically defragment the `etcd` members backing a `DataStore`, as set by its `spec.defragmentation` field: it runs etcd-defrag in a `CronJob`, keeps it in sync with the `DataStore`, the rotation of its certificates included, and reports the outcome of every defragmentation in the `DataStore` status. See the [Kamaji Datastore Defragmentation guide](https://kamaji.clastix.io/guides/datastore-defragmentation/) for the details.

The chart renders the `spec.defragmentation` field of its `DataStore` from the `datastore.defragmentation` values, and the `datastore.defragmentation.schedule` value enables it:

```yaml
datastore:
  enabled: true
  defragmentation:
    # every Sunday at 03:00
    schedule: "0 3 * * 0"
    timeZone: Europe/Rome
    # defragment a member only when it exceeds 80% of the quota, or when at least 200MiB can be reclaimed
    rule: "dbQuotaUsage > 0.8 || dbSizeFree > 200*1024*1024"
```

```bash
helm upgrade kamaji-etcd clastix/kamaji-etcd -n kamaji-etcd --reuse-values \
  --set datastore.defragmentation.schedule="0 3 * * 0"
```

The chart already fulfills the requirements of the Kamaji defragmentation:

- The `DataStore` client certificate is issued for the `root` user, which `etcd` requires to grant the defragmentation, both with the self-signed certificates and with cert-manager.
- The storage quota of the defragmentation, used by the `dbQuota` and `dbQuotaUsage` variables of the rule, is taken from the `quotaBackendBytes` value, the same set as the `--quota-backend-bytes` flag of the `etcd` members: there's no need to keep them aligned by hand.
- The `etcd` members compact their history on their own, as set by the `autoCompactionMode` and `autoCompactionRetention` values, since Kamaji runs etcd-defrag without compaction: don't disable the auto-compaction, otherwise the history keeps growing, and the defragmentation has little to reclaim.

Further values set the etcd-defrag image, the `Job` deadline and history, the scheduling constraints and security contexts of its `Pod`, and further etcd-defrag arguments: see the `datastore.defragmentation` values in the [chart README](../charts/kamaji-etcd/README.md). When left empty, the Kamaji defaults apply.

Keep in mind:

- It requires a Kamaji release supporting the `DataStore` `spec.defragmentation` field: with an older one, the API server rejects the `DataStore` as soon as the schedule is set. Leaving the schedule empty, as by default, doesn't render the field.
- It requires the `DataStore` created by the chart, as set by the `datastore.enabled` value.
- The defragmentation must be set in the chart values, rather than on the `DataStore` itself, e.g. with `kubectl patch`: otherwise, the next `helm upgrade` removes it, and Kamaji disables the defragmentation.
- The defragmentation `CronJob` runs in the Kamaji namespace: its `Pod` must reach the `etcd` members in the release namespace, network policies included.
- Emptying the schedule disables the defragmentation: Kamaji deletes its `CronJob`, along with its `Jobs`.

## Scheduled defragmentation with the defrag.sh script

The `defrag.sh` script is designed to create and schedule jobs for periodically defragment data on a `kamaji-etcd` instance. The script generates Kubernetes CronJob manifests and applies them to the specified namespace. Make sure you set the defragmentation criteria according to your environment needs. 

Don't use it along with the [scheduled defragmentation with Kamaji](#scheduled-defragmentation-with-kamaji): the defragmentations of the two `CronJobs` could overlap.

### Usage
To run the script, use the following command:

```bash
./defrag.sh [-e etcd_name] [-s etcd_service] [-n etcd_namespace] [-j schedule]
```

### Parameters

- `-e etcd_name`: Name of the etcd StatefulSet (default: `kamaji-etcd`)
- `-s etcd_service`: Name of the etcd service (default: `kamaji-etcd`)
- `-n etcd_namespace`: Namespace of the etcd StatefulSet (default: `kamaji-system`)
- `-j schedule`: Cron schedule for the defrag job (default: `"0 0 * * *"`, which means daily at midnight)

### Example

To run the script with custom parameters:

```bash
./defrag.sh -e kamaji-etcd -s kamaji-etcd -n kamaji-system -j "14 9 * * 1-5"
```
This will create a Kubernetes CronJob manifest with the specified parameters and apply it to the cluster.

### Debug mode
To run the script in debug mode set the environment variable `DEBUG`:

``` bash
export DEBUG=1
```
