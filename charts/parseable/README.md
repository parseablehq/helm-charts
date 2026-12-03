# Parseable Helm Chart

```sh
helm repo add parseable https://charts.parseable.com
helm repo update

helm pull parseable/parseable --untar
cd parseable
```

`values.yaml` holds the defaults. The pulled chart includes local overlays
for each topology and store. The `overlays/enterprise.yaml` overlay selects
distributed mode; use the values below for Enterprise standalone.

```
overlays/
  standalone.yaml   single all-in-one pod (local-store)
  aws.yaml          distributed on S3
  gcp.yaml          distributed on GCS
  azure.yaml        distributed on Azure Blob
  enterprise.yaml   adds prism; layer on top of a store overlay
```

## Standalone Enterprise (single pod, local-store)

Enterprise standalone requires image v3.2.8 or later. Follow these steps to
deploy it with local storage. For OSS standalone, leave `enterprise.enabled`
false and configure `parseable.image` instead of `parseable.enterprise.image`.

**1. Create namespace**

```sh
kubectl create namespace parseable
```

**2. Create secret file**

```sh
cat <<'EOF' > parseable-env-secret
username=admin
password=admin
EOF
```

**3. Create Kubernetes Secret**

```sh
chmod 600 parseable-env-secret

kubectl create secret generic parseable-env-secret \
  --namespace parseable \
  --from-env-file=parseable-env-secret
```

**4. Refresh the Helm repository**

```sh
helm repo update parseable
```

**5. Create override file**

Create a `standalone-values.yaml` file with the following configuration:

```yaml
parseable:
  deploymentMode: standalone

  enterprise:
    enabled: true
    image:
      repository: quay.io/parseablehq/parseable-enterprise
      tag: "v3.2.8"
      pullPolicy: Always

  store:
    type: local-store
    secretName: parseable-env-secret

  standalone:
    unified:
      env:
        RUST_LOG: warn
      resources:
        requests:
          cpu: 250m
          memory: 1Gi
        limits:
          cpu: 500m
          memory: 4Gi
      persistence:
        staging:
          enabled: true
          storageClass: <storage-class>
          accessMode: ReadWriteOnce
          size: 5Gi
        data:
          enabled: true
          storageClass: <storage-class>
          accessMode: ReadWriteOnce
          size: 5Gi
```

Replace `<storage-class>` with your Kubernetes storage class. Both data and
staging use PVCs in this example. Disabling data persistence uses `emptyDir`
and loses local data when the pod is replaced; staging persistence must also
be disabled in that case. Choose PVC settings before installation because
Kubernetes does not allow changing StatefulSet `volumeClaimTemplates` in place.

With no `enterprise.license` values, the Enterprise image uses its built-in
license. A provided license JSON requires `enterprise.license.secretName` and
`dataKey`. Enterprise standalone does not support legacy license signatures.
It does not need a cluster secret.

**6. Install Parseable**

```sh
helm upgrade --install parseable parseable/parseable \
  --namespace parseable \
  --values ./standalone-values.yaml \
  --wait --timeout 10m
```

**7. Port-forward and access Parseable**

```sh
kubectl -n parseable port-forward svc/parseable-standalone-service 8000:80
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

### Upgrading an existing standalone installation

If standalone Parseable was installed with chart 3.0.2 or earlier, do not
upgrade it directly to chart 3.1.0 or newer. Create a separate installation,
migrate and verify the data, and then move traffic. New installations are
unaffected.

---

## Distributed (high availability)

Distributed mode requires S3, GCS, or Azure Blob storage; `local-store` is
standalone only. Enterprise distributed nodes require a cluster secret. With
custom values, add `cluster.secret` to `store.secretName`; the
`overlays/enterprise.yaml` overlay instead uses the separate
`parseable-cluster-secret` Secret.

Choose distributed PVC settings before installation. Changing ingestor staging
or Enterprise querier hot-tier persistence later requires recreating the
affected StatefulSet because its `volumeClaimTemplates` are immutable.

For installation steps, see the [Distributed Kubernetes Installation Guide](https://www.parseable.com/docs/self-hosted/installation/distributed/kubernetes).

## Upgrading to 3.2.7

Chart 3.2.7 changes `parseable.datasets` from a list into a reconciliation
object. Existing dataset values must be migrated before upgrading:

- Move the old dataset list under `datasets.items`.
- Add `datasets.enabled: true` to manage datasets.
- Add the required `telemetryType` and `logSource` fields to every item.
- Keep the existing `retention.duration` and `retention.action` fields.
  `action` currently supports only `delete`.

```yaml
# Before 3.2.7
parseable:
  datasets:
    - name: sample-dataset
      retention:
        action: delete
        duration: 30d

# 3.2.7 and newer
parseable:
  datasets:
    enabled: true
    items:
      - name: sample-dataset
        telemetryType: logs
        logSource: json
        retention:
          action: delete
          duration: 30d
```

This also changes lifecycle behavior. Before 3.2.7, the chart only created or
updated datasets listed in values. In 3.2.7, `enabled: true` makes `items` the
complete desired set: user datasets absent from the list are deleted, including
their data, and `items: []` requests deletion of all user datasets. Review the
list before upgrading. To preserve the old `datasets: []` behavior and leave
existing datasets unchanged, omit `datasets` or use:

```yaml
parseable:
  datasets:
    enabled: false
```

When removing only a retention rule, keep the dataset in `items`, set
`retention.duration` to `0d` or an empty string, and retain `action: delete`.
Installations that did not list any datasets are unaffected after removing the
legacy `datasets: []` value or replacing it with `enabled: false` as above.

## Resources as code

Datasets, API keys, dashboards, alert targets, and alerts can be reconciled on
install and upgrade. Each resource section follows the same lifecycle rules:

- Omit the section or set `enabled: false` to leave server resources unchanged.
- Set `enabled: true` and provide `items`; the list becomes the complete desired
  set, not a partial list.
- An empty `items: []` requests deletion or revocation of every managed resource
  of that type. Resources created through the UI can also be removed.

Review the desired lists carefully before upgrading a release. Datasets are
reconciled before API keys, dashboards, targets, and alerts; targets are applied
before alerts and obsolete targets are removed after alert reconciliation.

Before applying these lists, a preflight Job checks for deletions and
replacements. If it finds any, Helm stops and reports the affected resources.
Add resources to `items` to keep them, or disable that section. If Helm shows
only `Job Failed`, read the report with
`kubectl logs job/<fullname>-as-code-preflight -n <namespace>` before retrying.

To approve the reported changes, rerun the upgrade with
`--set parseable.force.destructiveChanges=true`. This skips the preflight check;
the resource Jobs still run. Set the value back to `false` in your next Helm
command or Argo CD Helm parameters so future removals are checked again.

## Datasets

Set `parseable.datasets.enabled: true` and provide the complete dataset list.
Every item requires `name`, `telemetryType`, and `logSource`. OpenTelemetry
sources must match their telemetry type: `otel-logs`/`logs`,
`otel-metrics`/`metrics`, or `otel-traces`/`traces`. Dataset names, telemetry
types, and log sources cannot be changed in place. Renaming a dataset creates a
new one and deletes the old dataset, including its data.

```yaml
parseable:
  datasets:
    enabled: true
    items:
      - name: payment-traces
        telemetryType: traces
        logSource: otel-traces
        tags: [agent-observability]
        retention:
          duration: 30d
          action: delete
        smartCache:
          size: 10Gi
```

Retention duration must be `1d` through `3650d`; use `0d` or `""` to remove
the rule. `action` is required whenever `retention` is present and only `delete`
is supported. Smart Cache is Enterprise-only, has a 10 GiB minimum, and can be
removed with `0Gi` or `""`. Ensure the querier has enough hot-tier capacity.
The `agent-observability` tag requires a traces/`otel-traces` dataset.

## API keys

Set `parseable.apiKeys.enabled: true` and provide the complete key list. Each
item requires a unique `name` and an `apiKeyType` of `ingestor` or `query`.
Omit `secretKeyRef` to let Parseable generate a value for a new key; the value
is printed once in Job output and may therefore be retained by CI logs. Save it
securely. To supply a key, store an RFC 4122 UUID v4 in a Secret in the release
namespace and reference its field. Never put key values directly in values.

```yaml
parseable:
  apiKeys:
    enabled: true
    items:
      - name: payment-ingest
        apiKeyType: ingestor
        secretKeyRef:
          name: parseable-api-keys
          key: PAYMENT_KEY
      - name: payment-query
        apiKeyType: query
```

Changing `apiKeyType` requires revoking and recreating the key. With
`enabled: true`, keys absent from `items` are revoked; `items: []` revokes all
keys.

## Dashboards from values or ConfigMaps

Set `parseable.dashboards.enabled: true` and list dashboards under `items`.
Use `json` for a complete exported dashboard or `configMap` for the exact name
of a ConfigMap that already contains one dashboard JSON entry. The JSON key
inside that ConfigMap can have any name.

```yaml
parseable:
  dashboards:
    enabled: true
    items:
      - name: payments
        json: |
          {"tiles": []}
      - name: orders
        configMap: orders-dashboard
        namespace: parseable
      - name: operations
        configMap: operations-dashboard
        namespace: monitoring
```

`name` becomes the dashboard title. Each dashboard entry must provide exactly one of
`json` or `configMap`. Each `configMap` item needs `namespace`, including
ConfigMaps in the release namespace. The chart creates a ConfigMap for each
inline dashboard and grants the Job read access to referenced ConfigMaps.
Your Helm installer needs permission to create a Role and RoleBinding in each
referenced namespace.

The Job validates every dashboard before changing Parseable. The list is the
complete desired set: dashboards missing from it are deleted, including
dashboards created in the UI. Set `items: []` to delete all dashboards.
Omit `dashboards` or set `enabled: false` to leave them unchanged. Run
`helm upgrade` to apply changes to values or referenced ConfigMaps.

## Alerts from values or ConfigMaps

Set `parseable.alerts.enabled: true` and list alerts under `items`. Use `json`
for complete exported alert JSON or `configMap` for the exact name of an
existing ConfigMap with one JSON entry in `data`. The key can have any name.
For either source, optional `name` overrides the JSON `title`; otherwise
the JSON `title` is used. Keep target ULIDs in the `targets` list; configure
targets with `parseable.targets` or create them in Parseable first.

```yaml
parseable:
  alerts:
    enabled: true
    items:
      - name: Payment failures # Optional title override
        json: |
          {
            "severity": "high",
            "title": "Payment errors",
            "query": "SELECT COUNT(*) AS count FROM payment_logs HAVING count > 0",
            "queryType": "builder",
            "datasets": ["payment_logs"],
            "alertType": "threshold",
            "thresholdConfig": {"operator": ">", "value": 0},
            "evalConfig": {"rollingWindow": {"evalStart": "1 day", "evalEnd": "now", "evalFrequency": 10}},
            "targets": ["01H7Z0XQ9G6K3JY1F5Z2X8V4E3"],
            "notificationConfig": {"interval": 1}
          }
      - name: Order failures # Optional title override
        configMap: orders-alert
        namespace: parseable
      - configMap: operations-alert
        namespace: monitoring
```

Each alert entry must have exactly one of `json` or `configMap`. The chart creates a
ConfigMap for inline JSON. Each `configMap` item needs `namespace`, including
ConfigMaps in the Helm release namespace. The Job gets read-only access to the
referenced ConfigMaps; the Helm installer needs permission to create a Role and
RoleBinding in each referenced namespace.

Targets are reconciled before alerts. The Job validates all alert JSON and
target references before making API changes. An alert without `id` is matched
by its unique title; include its existing ID to rename it. The alert list is
the complete desired set: alerts absent from it are deleted, including
UI-created alerts. Set `items: []` to delete all alerts. Omit `alerts`
or set `enabled: false` to leave them unchanged. Run `helm upgrade` to apply
changes to values or referenced ConfigMaps.

## Alert targets

Set `parseable.targets.enabled: true` and provide the complete target list.
Every item requires a stable 26-character ULID `id`, a unique `title`, a `type`
of `slack`, `webhook`, or `alertManager`, and an `endpointSecretRef`. Endpoint
URLs and AlertManager credentials must be stored in Secrets in the release
namespace.

```yaml
parseable:
  targets:
    enabled: true
    items:
      - id: 01K9QQ9QC51KD43TE4HTJ4MW1D
        title: payments-webhook
        type: webhook
        endpointSecretRef:
          name: alert-target-secrets
          key: PAYMENTS_URL
        skipTlsCheck: false
        customHeaders:
          X-Team: payments
```

Webhook targets additionally accept `skipTlsCheck` and `customHeaders`.
AlertManager targets accept `skipTlsCheck` and require both
`usernameSecretRef` and `passwordSecretRef` when Basic Auth is used. Slack
targets accept no additional fields. Target titles cannot be changed in place,
and replacing an ID is blocked while an alert still uses the old target.

## Upgrade / Uninstall

```sh
helm upgrade parseable ./ -n parseable -f overlays/aws.yaml
helm uninstall parseable -n parseable
```
