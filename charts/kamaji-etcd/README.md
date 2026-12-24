# kamaji-etcd

![Version: 0.19.0](https://img.shields.io/badge/Version-0.19.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 3.6.12](https://img.shields.io/badge/AppVersion-3.6.12-informational?style=flat-square)

Helm chart for deploying a multi-tenant `etcd` cluster.

[Kamaji](https://github.com/clastix/kamaji) turns any Kubernetes cluster into an _admin cluster_ to orchestrate other Kubernetes clusters called _tenant clusters_.
The Control Plane of a _tenant cluster_ is made of regular pods running in a namespace of the _admin cluster_ instead of a dedicated set of Virtual Machines.
This solution makes running control planes at scale cheaper and easier to deploy and operate.

As of any Kubernetes cluster, a _tenant cluster_ needs a datastore where to save the state and be able to retrieve data.
This chart provides a multi-tenant `etcd` as datastore for Kamaji as well as a standalone multi-tenant `etcd` cluster.

## Install kamaji-etcd

To install the Chart with the release name `kamaji-etcd`:

        helm repo add clastix https://clastix.github.io/charts
        helm repo update
        helm install kamaji-etcd clastix/kamaji-etcd -n kamaji-etcd --create-namespace

Show the status:

        helm status kamaji-etcd -n kamaji-etcd

Upgrade the Chart

        helm upgrade kamaji-etcd -n kamaji-etcd clastix/kamaji-etcd

Uninstall the Chart

        helm uninstall kamaji-etcd -n kamaji-etcd

## Readiness probe

By default the etcd pods only have a liveness probe, so a member counts as Ready as soon as it runs, even before it has joined the cluster.
Setting `readinessProbe` to etcd's `/readyz` endpoint (see the example in `values.yaml`) makes a member Ready only once it is part of a cluster with quorum and has caught up,
so the client Service and the PodDisruptionBudget only count members that can serve.

`/readyz` needs quorum, so the pods must be started together: `readinessProbe` requires `podManagementPolicy: Parallel`, and the chart refuses to render otherwise.
The headless Service publishes not-ready addresses, so members can always reach each other while they start.

`podManagementPolicy` cannot be changed on an existing StatefulSet. To switch an existing release, delete the StatefulSet without deleting its pods and volumes, then upgrade:

        kubectl -n kamaji-etcd delete statefulset kamaji-etcd --cascade=orphan
        helm upgrade kamaji-etcd -n kamaji-etcd clastix/kamaji-etcd --reuse-values --set podManagementPolicy=Parallel --set-json 'readinessProbe={"httpGet":{"path":"/readyz","port":2381},"periodSeconds":5,"failureThreshold":3}'

The new StatefulSet adopts the running pods and replaces them one at a time, keeping their data.

## Customize the installation

There are two methods for specifying overrides of values during Chart installation: `--values` and `--set`.

The `--values` option is the preferred method because it allows you to keep your overrides in a YAML file, rather than specifying them all on the command line.
Create a copy of the YAML file `values.yaml` and add your overrides to it.

Specify your overrides file when you install the Chart:

        helm upgrade kamaji-etcd --install --namespace kamaji-etcd --create-namespacekamaji-etcd --values myvalues.yaml

The values in your overrides file `myvalues.yaml` will override their counterparts in the Chart's values.yaml file.
Any values in `values.yaml` that weren't overridden will keep their defaults.

If you only need to make minor customizations, you can specify them on the command line by using the `--set` option. For example:

        helm upgrade kamaji-etcd --install --namespace kamaji-etcd --create-namespace kamaji-etcd --set replicas=5

Here the values you can override:

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | Kubernetes affinity rules to apply to etcd pods |
| alerts.annotations | object | `{}` | Assign additional Annotations |
| alerts.enabled | bool | `false` | Enable alerts for Alertmanager |
| alerts.labels | object | `{}` | Assign additional labels according to Prometheus' Alerts matching labels |
| alerts.namespace | string | `""` | Install the Alerts into a different Namespace, as the monitoring stack one (default: the release one) |
| alerts.rules | list | `[]` | The rules for alerts |
| autoCompactionMode | string | `"periodic"` | Interpret 'auto-compaction-retention' one of: periodic|revision. Use 'periodic' for duration based retention, 'revision' for revision number based retention. |
| autoCompactionRetention | string | `"5m"` | Auto compaction retention length. 0 means disable auto compaction. |
| certManager.ca.create | bool | `true` |  |
| certManager.ca.nameOverride | string | `""` |  |
| certManager.ca.validity | string | `"87600h"` | CertManager etcd CA validity |
| certManager.caBundle.additionalCASecrets | list | `[]` | Additional CA Secrets to concatenate in, alongside this chart's own CA (certManager.ca), which is always included first - e.g. the external root CA that certManager.issuerRef chains up to. Unlike a cert-manager-issued Secret, a manually provisioned one may only have `tls.crt` (no `ca.crt`) - set `key` per entry to match whatever that specific Secret actually has. |
| certManager.caBundle.enabled | bool | `false` | Build etcd's trusted-ca-file as a merged bundle of CA sources via an init container in the etcd Pods, instead of relying on trust-manager. Required when certManager.issuerRef points to an Issuer backed by a CA that is itself signed by another, external CA (a chained/intermediate setup): in that case cert-manager only ever propagates a single certificate into a Certificate's secret ca.crt field, so etcd would trust either the intermediate or the root, never both. The init container reads each source Secret directly (across namespaces, via the etcd Pods' own ServiceAccount RBAC - no fixed "trust namespace" restriction to work around) and writes the concatenated PEM into an emptyDir which etcd uses as its trusted-ca-file. It only re-syncs when a Pod (re)starts, not continuously - if a source CA rotates, perform a rollout restart of the etcd StatefulSet to refresh it. Unlike a Helm hook, this is compatible with `helm install --wait`: the init container waits for cert-manager to populate the source Secrets, restarting until they are available. |
| certManager.caBundle.image | object | `{"pullPolicy":"IfNotPresent","repository":"clastix/kubectl","tag":"v1.37"}` | Container image for the ca-bundle init container. Only needs a POSIX shell and kubectl. |
| certManager.caBundle.ownCAKey | string | `"tls.crt"` | Secret data key holding this chart's own CA certificate (certManager.ca). When a cert-manager-issued CA Certificate's Secret pointing to an already existing CA, the `ca.crt` key contains the root certificate, and `tls.crt` the intermediate one, so the default is pointing to the latter; override only if certManager.ca ends up backed by something that doesn't follow that convention. |
| certManager.clientCert.create | bool | `true` |  |
| certManager.clientCert.nameOverride | string | `""` |  |
| certManager.enabled | bool | `false` | Enable CertManager for etcd certificates |
| certManager.issuerRef | object | `{}` | CertManager Issuer to use for the etcd certificates |
| certManager.peerCert.additionalDnsNames | list | `[]` |  |
| certManager.peerCert.create | bool | `true` |  |
| certManager.peerCert.nameOverride | string | `""` |  |
| certManager.serverCert.additionalDnsNames | list | `[]` |  |
| certManager.serverCert.create | bool | `true` |  |
| certManager.serverCert.nameOverride | string | `""` |  |
| clientPort | int | `2379` | The client request port. |
| clusterDomain | string | `"cluster.local"` | Domain of the Kubernetes cluster. |
| datastore.annotations | object | `{}` | Assign additional Annotations to the datastore |
| datastore.defragmentation.activeDeadlineSeconds | string | `""` | Duration in seconds a defragmentation Job can be active, pending included, before being terminated and reported as failed. When empty, the Kamaji default is used |
| datastore.defragmentation.affinity | object | `{}` | Kubernetes affinity rules to apply to the defragmentation Job |
| datastore.defragmentation.extraArgs | list | `[]` | Further etcd-defrag arguments, appended to the ones managed by Kamaji, e.g. a longer command timeout for large databases |
| datastore.defragmentation.image | string | `""` | Image of etcd-defrag run by the defragmentation Job. When empty, the Kamaji default is used |
| datastore.defragmentation.imagePullSecrets | list | `[]` | Secrets pulling the etcd-defrag image, which must exist in the Kamaji namespace |
| datastore.defragmentation.jobsHistoryLimit | string | `""` | Number of the most recent defragmentation Jobs retained, regardless of their outcome, up to 100. When empty, the Kamaji default is used |
| datastore.defragmentation.nodeSelector | object | `{}` | Kubernetes node selector rules to schedule the defragmentation Job |
| datastore.defragmentation.podSecurityContext | object | `{}` | The securityContext to apply to the defragmentation pod. When empty, Kamaji runs it as non-root with the RuntimeDefault seccomp profile |
| datastore.defragmentation.rule | string | `""` | Boolean expression evaluated for each etcd member, deciding whether it must be defragmented, e.g. "dbQuotaUsage > 0.8 || dbSizeFree > 200*1024*1024". When empty, every member is defragmented |
| datastore.defragmentation.schedule | string | `""` | Schedule of the defragmentation in Cron format, e.g. "0 3 * * 0" for every Sunday at 03:00. Leave it empty to disable the defragmentation |
| datastore.defragmentation.securityContext | object | `{}` | The securityContext to apply to the etcd-defrag container. When empty, Kamaji disallows privilege escalation and drops all the capabilities |
| datastore.defragmentation.timeZone | string | `""` | Time zone of the schedule, as a name of the tz database, e.g. "Etc/UTC". When empty, the schedule follows the time zone of the kube-controller-manager |
| datastore.defragmentation.tolerations | list | `[]` | Kubernetes node taints that the defragmentation Job would tolerate |
| datastore.enabled | bool | `true` | Create a datastore custom resource for Kamaji |
| datastore.headless | bool | `true` | Expose the headless service endpoints in the datastore. Set to false to expose with regular service. |
| datastore.name | string | `""` | Name of Kamaji datastore, set to fully qualified etcd name when null or not provided |
| extraArgs | list | `[]` | A list of extra arguments to add to the etcd default ones |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` | Pull policy to use |
| image.repository | string | `"quay.io/coreos/etcd"` | Install image from specific repo  |
| image.tag | string | `""` | Install image with specific tag, overwrite the tag in the chart |
| imagePullSecrets | list | `[]` |  |
| initialClusterState | string | `"new"` | The etcd `--initial-cluster-state`, `new` or `existing`. `existing` is for a member that rejoins a running cluster with an empty data directory after `etcdctl member add`; etcd ignores it on a member that already has data |
| initialClusterToken | string | `"kamaji"` | The etcd `--initial-cluster-token`. A distinct token per cluster keeps members of different clusters from joining each other |
| jobs.affinity | object | `{}` | Kubernetes affinity rules to apply to ancillary jobs |
| jobs.cfssl | object | `{"image":"cfssl/cfssl","tag":"v1.7.2"}` | addional images to use for ancillary jobs |
| jobs.etcd.image | string | `"quay.io/coreos/etcd"` |  |
| jobs.etcd.pullPolicy | string | `"IfNotPresent"` |  |
| jobs.etcd.tag | string | `"v3.5.6"` |  |
| jobs.kubectl.image | string | `"clastix/kubectl"` |  |
| jobs.kubectl.tag | string | `""` |  |
| jobs.nodeSelector | object | `{"kubernetes.io/os":"linux"}` | Kubernetes node selector rules for ancillary jobs |
| jobs.tolerations | list | `[]` | Kubernetes node taints that the ancillary jobs would tolerate |
| livenessProbe | object | `{"failureThreshold":3,"httpGet":{"path":"/livez","port":2381,"scheme":"HTTP"},"initialDelaySeconds":10,"periodSeconds":10,"timeoutSeconds":15}` | The livenessProbe for the etcd container |
| metricsPort | int | `2381` | The port where etcd exposes metrics. |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{"kubernetes.io/os":"linux"}` | Kubernetes node selector rules to schedule etcd |
| peerApiPort | int | `2380` | The peer API port which servers are listening to. |
| persistentVolumeClaim.accessModes | list | `["ReadWriteOnce"]` | The Access Mode to storage |
| persistentVolumeClaim.customAnnotations | object | `{}` | The custom annotations to add to the PVC |
| persistentVolumeClaim.retentionPolicyWhenDeleted | string | `"Retain"` | What happens to PVCs created when the StatefulSet is deleted. `Retain` causes PVCs to not be affected by StatefulSet deletion, `Delete` policy causes those PVCs to be deleted |
| persistentVolumeClaim.size | string | `"8Gi"` | The size of persistent storage for etcd data  |
| persistentVolumeClaim.storageClassName | string | `""` | A specific storage class |
| podAnnotations | object | `{}` | Annotations to add to all etcd pods |
| podDisruptionBudget.enabled | bool | `false` | Create a PodDisruptionBudget for the etcd pods, so that voluntary disruptions (e.g. node drains) cannot evict more members than the cluster can lose while keeping quorum |
| podDisruptionBudget.maxUnavailable | int | `1` | Maximum number of etcd pods that can be unavailable during a voluntary disruption. Ignored when minAvailable is set |
| podDisruptionBudget.minAvailable | string | `""` | Minimum number of etcd pods that must stay available during a voluntary disruption. Takes precedence over maxUnavailable when set |
| podLabels | object | `{"application":"kamaji-etcd"}` | Labels to add to all etcd pods |
| podManagementPolicy | string | `"OrderedReady"` | How the StatefulSet creates and deletes etcd pods, `OrderedReady` or `Parallel`. Must be `Parallel` when readinessProbe is set. It cannot be changed on an existing StatefulSet: see "Readiness probe" in the README |
| podSecurityContext | object | `{}` | The securityContext to apply to etcd pods |
| priorityClassName | string | `"system-cluster-critical"` | The priorityClassName to apply to etcd |
| quotaBackendBytes | string | `"8589934592"` | Raise alarms when backend size exceeds the given quota. It will put the cluster into a maintenance mode which only accepts key reads and deletes.  |
| readinessProbe | object | `{}` | The readinessProbe for the etcd container, disabled by default. `/readyz` on the metricsPort is the recommended check (see the commented example), and it needs `podManagementPolicy: Parallel`: see "Readiness probe" in the README |
| replicas | int | `3` | Size of the etcd cluster |
| resources | object | `{"limits":{},"requests":{}}` | Resources assigned to the etcd containers |
| securityContext | object | `{"allowPrivilegeEscalation":false}` | The securityContext to apply to etcd containers |
| selfSignedCertificates.enabled | bool | `true` | Enables the generation of self-signed certificates for etcd using the cfssl, and kubectl jobs. |
| serviceAccount | object | `{"create":true,"name":""}` | Install an etcd with enabled multi-tenancy |
| serviceAccount.create | bool | `true` | Create a ServiceAccount, required to install and provision the etcd backing storage (default: true) |
| serviceAccount.name | string | `""` | Define the ServiceAccount name to use during the setup and provision of the etcd backing storage (default: "") |
| serviceMonitor.annotations | object | `{}` | Assign additional Annotations |
| serviceMonitor.enabled | bool | `false` | Enable ServiceMonitor for Prometheus |
| serviceMonitor.endpoint.interval | string | `"15s"` | Set the scrape interval for the endpoint of the serviceMonitor |
| serviceMonitor.endpoint.metricRelabelings | list | `[]` | Set metricRelabelings for the endpoint of the serviceMonitor |
| serviceMonitor.endpoint.relabelings | list | `[]` | Set relabelings for the endpoint of the serviceMonitor |
| serviceMonitor.endpoint.scrapeTimeout | string | `""` | Set the scrape timeout for the endpoint of the serviceMonitor |
| serviceMonitor.labels | object | `{"release":"kube-prometheus-stack"}` | Assign additional labels according to Prometheus' serviceMonitorSelector matching labels. By default, it uses the kube-prometheus-stack one. |
| serviceMonitor.matchLabels | object | `{}` | Change matching labels. By default, it uses client service labels. |
| serviceMonitor.namespace | string | `""` | Install the ServiceMonitor into a different namespace than release one. |
| serviceMonitor.serviceAccount | object | `{"name":"kube-prometheus-stack-prometheus","namespace":"monitoring-system"}` | ServiceAccount for scraping metrics from etcd. By defult, it uses the kube-prometheus-stack one. |
| serviceMonitor.serviceAccount.name | string | `"kube-prometheus-stack-prometheus"` | ServiceAccount name |
| serviceMonitor.serviceAccount.namespace | string | `"monitoring-system"` | ServiceAccount namespace |
| serviceMonitor.targetLabels | list | `[]` | Set targetLabels for the serviceMonitor |
| snapshotCount | string | `"10000"` | Number of committed transactions to trigger a snapshot to disk. |
| tolerations | list | `[]` | Kubernetes node taints that the etcd pods would tolerate |
| topologySpreadConstraints | list | `[]` | Kubernetes topology spread constraints to apply to etcd pods |
| updateStrategy | object | `{}` | The updateStrategy of the etcd StatefulSet, empty by default to keep the Kubernetes default (`RollingUpdate`). `{type: OnDelete}` replaces a member only when its pod is deleted, for example to replace members one at a time |

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Adriano Pezzuto | <adriano@clastix.io> | <https://clastix.io> |
| Dario Tranchitella | <dario@clastix.io> | <https://clastix.io> |

## Source Code

* <https://github.com/clastix/kamaji-etcd>
