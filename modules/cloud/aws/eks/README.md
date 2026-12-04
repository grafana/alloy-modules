# EKS Module

Handles scraping Amazon EKS control plane metrics that are not available from the kube-apiserver `/metrics` endpoint.

On EKS (Kubernetes `1.28` and above) these metrics are served through the apiserver aggregation layer under the `metrics.eks.amazonaws.com` API group, see [Fetch control plane raw metrics in Prometheus format](https://docs.aws.amazon.com/eks/latest/userguide/view-raw-metrics.html).

Each endpoint is a separate component, only the components that are used in your Alloy config are instantiated and scraped.

## Per-instance scraping

The EKS control plane runs several kube-apiserver instances, and each one answers `metrics.eks.amazonaws.com` requests with the metrics of the kube-scheduler and kube-controller-manager running alongside it. These components use leader election, so only the instance next to the leader returns complete metrics:

-   `resourcemetrics` is empty on standby instances.
-   Scheduling and controller metrics (e.g. `scheduler_schedule_attempts_total`, most `workqueue_*` series, `cronjob_controller_job_creation_skew_duration_seconds`) are only present on the leader's instance.
-   Gauges such as `scheduler_pending_pods` are reported as `0` by standby instances.

Scraping through the `kubernetes` service would return a random instance's metrics on every scrape. To avoid this, the components discover the apiserver instances from the `kubernetes` service `EndpointSlice` and scrape each one as a separate target, distinguished by the `instance` label. When querying, use `sum` for counters and histograms, and `max` for gauges, so the standby's zeros do not hide the leader's values.

## Requirements

-   Grafana Alloy `v1.5.0` or above (uses the namespaced standard library functions, e.g. `string.join`).
-   EKS cluster running Kubernetes `1.28` or above, the `v1.metrics.eks.amazonaws.com` `APIService` must exist (an admission webhook that blocks its creation will disable the feature). On other clusters the scrape fails.
-   The service account used by Alloy must be allowed to discover the apiserver instances and read the endpoints. `ksh/resourcemetrics` is only needed for the [`scheduler_resources`](#scheduler_resources) component, and is not listed in the AWS documentation:

```yaml
- apiGroups: ["discovery.k8s.io"]
  resources: ["endpointslices"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["metrics.eks.amazonaws.com"]
  resources: ["kcm/metrics", "ksh/metrics", "ksh/resourcemetrics"]
  verbs: ["get"]
```

## Components

All components share the same arguments, exports, and labels, only the scraped path and the default `job_label` differ.

-   [`scheduler`](#scheduler)
-   [`scheduler_resources`](#scheduler_resources)
-   [`controller_manager`](#controller_manager)

### `scheduler`

Scrapes [kube-scheduler](https://kubernetes.io/docs/concepts/overview/components/#kube-scheduler) metrics from `/apis/metrics.eks.amazonaws.com/v1/ksh/container/metrics`.

### `scheduler_resources`

Scrapes `kube_pod_resource_request` and `kube_pod_resource_limit` from `/apis/metrics.eks.amazonaws.com/v1/ksh/container/resourcemetrics`. These report the effective pod requests and limits as computed by the scheduler, which also covers [pod-level resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification), unlike the per-container kube-state-metrics series. These have a series per pod and resource, so cardinality can be high.

This component sets `honor_labels = true`, so the scraped `namespace` label (the pod's namespace) is kept instead of the target's `default`.

### `controller_manager`

Scrapes [kube-controller-manager](https://kubernetes.io/docs/concepts/overview/components/#kube-controller-manager) metrics from `/apis/metrics.eks.amazonaws.com/v1/kcm/container/metrics`.

## Arguments

| Name              | Required | Default                                                                                                                                    | Description                                                                                                                                         |
| :---------------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `forward_to`      | _yes_    | `list(MetricsReceiver)`                                                                                                                    | Must be a where scraped should be forwarded to                                                                                                      |
| `namespaces`      | _no_     | `["default"]`                                                                                                                              | The namespaces to look for targets in                                                                                                               |
| `port_name`       | _no_     | `https`                                                                                                                                    | The name of the `EndpointSlice` port to scrape metrics from                                                                                         |
| `label_selectors` | _no_     | `["kubernetes.io/service-name=kubernetes"]`                                                                                                | The [label selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) to use to find matching `EndpointSlices`           |
| `job_label`       | _no_     | `integrations/kubernetes/kube-scheduler`, `integrations/kubernetes/kube-scheduler-resources`, `integrations/kubernetes/kube-controller-manager` (per component) | The job label to add for all metrics                                                                                                                |
| `keep_metrics`    | _no_     | `(.+)`                                                                                                                                     | A regular expression of metrics to keep                                                                                                             |
| `drop_metrics`    | _no_     | `(^(go\|process)_.+$)`                                                                                                                     | A regular expression of metrics to drop                                                                                                             |
| `scrape_interval` | _no_     | `60s`                                                                                                                                      | How often to scrape metrics from the targets                                                                                                        |
| `scrape_timeout`  | _no_     | `10s`                                                                                                                                      | How long before a scrape times out                                                                                                                  |
| `max_cache_size`  | _no_     | `100000`                                                                                                                                   | The maximum number of elements to hold in the relabeling cache.  This should be at least 2x-5x your largest scrape target or samples appended rate. |
| `clustering`      | _no_     | `false`                                                                                                                                    | Whether or not [clustering](https://grafana.com/docs/alloy/latest/get-started/clustering/) should be enabled                                        |

## Exports

| Name     | Type                | Description                |
| :------- | :------------------ | :------------------------- |
| `output` | `list(map(string))` | List of discovered targets |

## Labels

The following labels are automatically added to exported targets.

| Label       | Description                                                                                       |
| :---------- | :------------------------------------------------------------------------------------------------ |
| `app`       | Derived from the service label value of `app.kubernetes.io/name`, `k8s-app`, or `app`             |
| `instance`  | The apiserver instance address (`<ip>:443`), set by the scrape                                    |
| `job`       | Set to the value of `argument.job_label.value`                                                    |
| `namespace` | The namespace the target was found in (for `scheduler_resources`, the pod's namespace)            |
| `service`   | Derived from the metadata label `__meta_kubernetes_service_name`                                  |
| `source`    | Constant value of `kubernetes`, denoting where the results came from, this can be useful for LBAC |

---

## Usage

```alloy
import.git "eks" {
  repository = "https://github.com/grafana/alloy-modules.git"
  revision = "main"
  path = "modules/cloud/aws/eks/metrics.alloy"
  pull_frequency = "15m"
}

// enable only the endpoints you need
eks.scheduler "scrape" {
  forward_to = [prometheus.remote_write.local.receiver]
}

eks.scheduler_resources "scrape" {
  forward_to = [prometheus.remote_write.local.receiver]
}

eks.controller_manager "scrape" {
  forward_to = [prometheus.remote_write.local.receiver]
}

// write the metrics
prometheus.remote_write "local" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"

    basic_auth {
      username = "example-user"
      password = "example-password"
    }
  }
}
```
