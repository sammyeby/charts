# Keycloak Helm Chart

A Helm chart for deploying [Keycloak](https://www.keycloak.org/) using SamSoft hardened Docker images.

## Overview

This chart deploys Keycloak, an open-source Identity and Access Management solution, on Kubernetes. It uses [SamSoft's hardened container images](https://github.com/sammyeby/images/blob/main/keycloak/README.md) that run as non-root with security best practices.

## Features

- **Hardened Images**: Uses SamSoft's security-hardened Keycloak images
- **Non-root Execution**: Runs as UID 1001 for enhanced security
- **Optimized Image Support**: Automatic detection of pre-built optimized and debug images
- **PostgreSQL Integration**: Bundled PostgreSQL subchart for database
- **High Availability**: Support for clustered deployments with Infinispan caching
- **Metrics & Monitoring**: Prometheus ServiceMonitor and metrics endpoint
- **Security**: Network policies, PodDisruptionBudget, and securityContext configuration
- **Ingress**: Built-in ingress support with TLS

## Prerequisites

- Kubernetes 1.23+
- Helm 3.8+
- PV provisioner support in the underlying infrastructure (for persistence)

## Installing the Chart

### From OCI Registry

```bash
helm install keycloak oci://ghcr.io/sammyeby/charts/keycloak \
  --namespace keycloak \
  --create-namespace \
  --set auth.adminPassword=your-admin-password \
  --set postgresql.auth.postgresPassword=your-postgres-password \
  --set postgresql.auth.password=your-keycloak-db-password
```

### From Source

```bash
helm dependency update keycloak
helm install keycloak ./keycloak \
  --namespace keycloak \
  --create-namespace
```

## Configuration

The following tables document all available configuration options in `values.yaml`.

---

### Global Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `global.imageRegistry` | string | `""` | Global Docker Image registry |
| `global.imagePullSecrets` | array | `[]` | Global Docker registry secret names as an array |
| `global.defaultStorageClass` | string | `""` | Global default StorageClass for Persistent Volume(s) |
| `global.security.allowInsecureImages` | boolean | `false` | Allows skipping image verification |
| `global.compatibility.openshift.adaptSecurityContext` | string | `"auto"` | Adapt the securityContext sections. Values: auto, force, disabled |

---

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `kubeVersion` | string | `""` | Override Kubernetes version reported by .Capabilities |
| `apiVersions` | array | `[]` | Override Kubernetes API versions reported by .Capabilities |
| `nameOverride` | string | `""` | String to partially override common.names.name |
| `fullnameOverride` | string | `""` | String to fully override common.names.fullname |
| `namespaceOverride` | string | `""` | String to fully override common.names.namespace |
| `commonLabels` | object | `{}` | Labels to add to all deployed objects |
| `commonAnnotations` | object | `{}` | Annotations to add to all deployed objects |
| `clusterDomain` | string | `"cluster.local"` | Default Kubernetes cluster domain |
| `extraDeploy` | array | `[]` | Extra Kubernetes objects to deploy with the release, rendered with `tpl` (for example a second Ingress that limits `/admin` to a VPN) |
| `diagnosticMode.enabled` | boolean | `false` | Enable diagnostic mode (all probes disabled, command overridden) |
| `diagnosticMode.command` | array | `["sleep"]` | Command to override all containers in diagnostic mode |
| `diagnosticMode.args` | array | `["infinity"]` | Args to override all containers in diagnostic mode |
| `useHelmHooks` | boolean | `true` | Enable use of Helm hooks if needed (e.g., on post-install jobs) |
| `usePasswordFiles` | boolean | `false` | Mount credentials as files in addition to env vars (for init scripts/sidecars) |

---

### Image Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `image.registry` | string | `"ghcr.io"` | Keycloak image registry |
| `image.repository` | string | `"sammyeby/keycloak"` | Keycloak image repository |
| `image.tag` | string | `"26.7.4"` | Keycloak image tag (immutable tags are recommended) |
| `image.digest` | string | `""` | Keycloak image digest (sha256:...). Overrides tag if set |
| `image.pullPolicy` | string | `"IfNotPresent"` | Keycloak image pull policy |
| `image.pullSecrets` | array | `[]` | Keycloak image pull secrets |
| `image.debug` | boolean | `false` | Enable Keycloak image debug mode |

**Image Variants**: [`ghcr.io/sammyeby/keycloak`](https://github.com/sammyeby/images/blob/main/keycloak/README.md) publishes three variants per version:

| Variant | Tag | Base | Image UID | Startup | Runtime providers/SPIs |
|---------|-----|------|-----------|---------|------------------------|
| Flexible (default) | `26.7.4` | Alpine | 1001 | Auto-builds when providers change | Yes |
| Optimized | `26.7.4-optimized` | Distroless | 65532 | Pre-built (~5s) | No — build-time only |
| Debug | `26.7.4-debug` | Distroless + busybox | 65532 | Pre-built (~5s) | No — build-time only |

The chart detects the pre-built variants from the tag — `26.7.4-optimized`, `26.7.4-debug`, and the floating `optimized`/`debug` tags (immutable versioned tags are still recommended). For those tags it:

- passes `start --optimized` instead of `start`
- keeps `containerSecurityContext.readOnlyRootFilesystem` at its configured value (default `true`)
- skips the `prepare-write-dirs` init container and the writable `lib` overlay (distroless has no `/bin/sh`)
- omits build-time env vars (`KC_HTTP_RELATIVE_PATH`, `KC_CACHE*`), which are already baked into the image

Flexible tags get the inverse: `readOnlyRootFilesystem` is forced to `false` so the Quarkus auto-build can write.

`containerSecurityContext.runAsUser` defaults to `1001` and works with all three variants — `/opt/keycloak` is world-readable and the pre-built variants never write to it. Set it (and `runAsGroup`/`podSecurityContext.fsGroup`) to `65532` if you want the pod to match the distroless image's own user.

---

### Authentication Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `auth.adminUser` | string | `"user"` | Keycloak administrator username |
| `auth.adminPassword` | string | `""` | Keycloak administrator password (auto-generated if empty) |
| `auth.existingSecret` | string | `""` | Existing secret containing Keycloak admin password |
| `auth.passwordSecretKey` | string | `""` | Key in existing secret for admin password |
| `auth.annotations` | object | `{}` | Additional custom annotations for Keycloak auth secret object |

---

### Keycloak Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `production` | boolean | `false` | Run Keycloak in production mode (TLS required unless using proxy) |
| `httpRelativePath` | string | `"/"` | Path relative to '/' for serving resources |
| `proxyHeaders` | string | `""` | Proxy headers configuration |
| `configuration` | string | `""` | Keycloak configuration (auto-generated if empty) |
| `existingConfigmap` | string | `""` | Name of existing ConfigMap with Keycloak configuration |
| `trustedCertsExistingSecret` | string | `""` | Name of existing Secret with trusted certificates |
| `adminRealm` | string | `"master"` | Name of the admin realm |
| `hostname` | string | `""` | Keycloak server hostname. Falls back to `ingress.hostname` if empty |
| `hostnameStrict` | boolean | `true` | Reject dynamically resolved hostnames (Keycloak default) |
| `httpEnabled` | boolean | `false` | Force enabling HTTP endpoint |
| `extraStartupArgs` | string | `""` | Extra default startup args |
| `initdbScripts` | object | `{}` | Dictionary of initdb scripts to run at first boot |
| `initdbScriptsConfigMap` | string | `""` | ConfigMap with initdb scripts (overrides initdbScripts) |
| `command` | array | `[]` | Override default container command |
| `args` | array | `[]` | Override default container args |
| `extraEnvVars` | array | `[]` | Extra environment variables |
| `extraEnvVarsCM` | string | `""` | Name of existing ConfigMap containing extra env vars |
| `extraEnvVarsSecret` | string | `""` | Name of existing Secret containing extra env vars |

---

### TLS/SSL Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `tls.enabled` | boolean | `false` | Enable TLS in Keycloak |
| `tls.usePemCerts` | boolean | `false` | Use PEM certificates instead of PKS12/JKS stores |
| `tls.autoGenerated.enabled` | boolean | `true` | Enable automatic TLS certificate generation |
| `tls.autoGenerated.engine` | string | `"helm"` | Certificate generation mechanism (helm or cert-manager) |
| `tls.autoGenerated.certManager.existingIssuer` | string | `""` | Name of existing Issuer (cert-manager only) |
| `tls.autoGenerated.certManager.existingIssuerKind` | string | `""` | Existing Issuer kind (cert-manager only) |
| `tls.autoGenerated.certManager.keySize` | number | `2048` | Key size for certificates (cert-manager only) |
| `tls.autoGenerated.certManager.keyAlgorithm` | string | `"RSA"` | Key algorithm for certificates (cert-manager only) |
| `tls.autoGenerated.certManager.duration` | string | `"2160h"` | Duration for certificates (cert-manager only) |
| `tls.autoGenerated.certManager.renewBefore` | string | `"360h"` | Renewal period for certificates (cert-manager only) |
| `tls.existingSecret` | string | `""` | Name of existing Secret with TLS certificates |
| `tls.certFilename` | string | `"tls.crt"` | Certificate filename in existing secret (PEM mode) |
| `tls.certKeyFilename` | string | `"tls.key"` | Certificate key filename in existing secret (PEM mode) |
| `tls.keystoreFilename` | string | `"keycloak.keystore.jks"` | Keystore filename in existing secret |
| `tls.truststoreFilename` | string | `"keycloak.truststore.jks"` | Truststore filename in existing secret |
| `tls.keystorePassword` | string | `""` | Password for keystore |
| `tls.truststorePassword` | string | `""` | Password for truststore |
| `tls.passwordsSecret` | string | `""` | Name of existing Secret with keystore/truststore passwords |

---

### Cache Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `cache.enabled` | boolean | `true` | Enable Keycloak distributed cache for Kubernetes |
| `cache.stack` | string | `"jdbc-ping"` | Cache stack to use |
| `cache.configFile` | string | `"cache-ispn.xml"` | Path to file for cache configuration |
| `cache.useHeadlessServiceWithAppVersion` | boolean | `false` | Create headless service with app version for ispn |
| `cache.javaOptsAppendExtra` | string | `""` | Extra java options to append |

---

### Logging Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `logging.output` | string | `"default"` | Log output format (default or json) |
| `logging.level` | string | `"INFO"` | Log level (FATAL, ERROR, WARN, INFO, DEBUG, TRACE, ALL, OFF) |

---

### Container Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `containerPorts.http` | number | `8080` | Keycloak HTTP container port |
| `containerPorts.https` | number | `8443` | Keycloak HTTPS container port |
| `containerPorts.management` | number | `9000` | Keycloak management container port |
| `extraContainerPorts` | array | `[]` | Extra list of additional ports for container |
| `extraVolumes` | array | `[]` | Extra list of additional volumes for pods |
| `extraVolumeMounts` | array | `[]` | Extra list of additional volumeMounts for container |
| `initContainers` | array | `[]` | Add additional init containers to pods |
| `sidecars` | array | `[]` | Add additional sidecar containers to pods |

---

### Security Context Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `podSecurityContext.enabled` | boolean | `true` | Enable pods' Security Context |
| `podSecurityContext.fsGroup` | number | `1001` | Pod Security Context fsGroup |
| `podSecurityContext.fsGroupChangePolicy` | string | `"Always"` | Filesystem group change policy |
| `podSecurityContext.sysctls` | array | `[]` | Set kernel settings using sysctl interface |
| `podSecurityContext.supplementalGroups` | array | `[]` | Set filesystem extra groups |
| `containerSecurityContext.enabled` | boolean | `true` | Enable containers' Security Context |
| `containerSecurityContext.runAsUser` | number | `1001` | Containers' Security Context runAsUser. Works with all variants; use `65532` to match the distroless image user on `-optimized`/`-debug` tags |
| `containerSecurityContext.runAsGroup` | number | `1001` | Containers' Security Context runAsGroup |
| `containerSecurityContext.runAsNonRoot` | boolean | `true` | Run containers as non-root |
| `containerSecurityContext.privileged` | boolean | `false` | Set container privileged |
| `containerSecurityContext.readOnlyRootFilesystem` | boolean | `true` | Read-only root filesystem. Automatically overridden to `false` for flexible images (kept for `-optimized`/`-debug` tags) |
| `containerSecurityContext.allowPrivilegeEscalation` | boolean | `false` | Allow privilege escalation |
| `containerSecurityContext.capabilities.drop` | array | `["ALL"]` | List of capabilities to drop |
| `containerSecurityContext.seccompProfile.type` | string | `"RuntimeDefault"` | Set seccomp profile type |
| `containerSecurityContext.seLinuxOptions` | object | `{}` | Set SELinux options in container |

---

### Resource Management Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `resourcesPreset` | string | `"small"` | Resource preset (none, nano, micro, small, medium, large, xlarge, 2xlarge) |
| `resources` | object | `{}` | Container resource requests and limits (overrides resourcesPreset) |

---

### Health Check Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `livenessProbe.enabled` | boolean | `true` | Enable livenessProbe |
| `livenessProbe.initialDelaySeconds` | number | `120` | Initial delay for livenessProbe |
| `livenessProbe.periodSeconds` | number | `1` | Period seconds for livenessProbe |
| `livenessProbe.timeoutSeconds` | number | `5` | Timeout seconds for livenessProbe |
| `livenessProbe.failureThreshold` | number | `3` | Failure threshold for livenessProbe |
| `livenessProbe.successThreshold` | number | `1` | Success threshold for livenessProbe |
| `readinessProbe.enabled` | boolean | `true` | Enable readinessProbe |
| `readinessProbe.initialDelaySeconds` | number | `30` | Initial delay for readinessProbe |
| `readinessProbe.periodSeconds` | number | `10` | Period seconds for readinessProbe |
| `readinessProbe.timeoutSeconds` | number | `1` | Timeout seconds for readinessProbe |
| `readinessProbe.failureThreshold` | number | `3` | Failure threshold for readinessProbe |
| `readinessProbe.successThreshold` | number | `1` | Success threshold for readinessProbe |
| `startupProbe.enabled` | boolean | `false` | Enable startupProbe |
| `startupProbe.initialDelaySeconds` | number | `30` | Initial delay for startupProbe |
| `startupProbe.periodSeconds` | number | `5` | Period seconds for startupProbe |
| `startupProbe.timeoutSeconds` | number | `1` | Timeout seconds for startupProbe |
| `startupProbe.failureThreshold` | number | `10` | Failure threshold for startupProbe |
| `startupProbe.successThreshold` | number | `1` | Success threshold for startupProbe |
| `customLivenessProbe` | object | `{}` | Custom Liveness probes |
| `customReadinessProbe` | object | `{}` | Custom Readiness probes |
| `customStartupProbe` | object | `{}` | Custom Startup probes |

---

### StatefulSet Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `replicaCount` | number | `1` | Number of Keycloak replicas to deploy |
| `updateStrategy.type` | string | `"RollingUpdate"` | StatefulSet update strategy type |
| `revisionHistoryLimitCount` | number | `10` | Number of controller revisions to keep |
| `minReadySeconds` | number | `0` | Seconds a pod needs to be ready before killing next during update |
| `statefulsetAnnotations` | object | `{}` | Extra annotations on StatefulSet resource |
| `automountServiceAccountToken` | boolean | `true` | Mount Service Account token in pods |
| `hostAliases` | array | `[]` | Pod host aliases |
| `podLabels` | object | `{}` | Extra labels for pods |
| `podAnnotations` | object | `{}` | Annotations for pods |
| `podManagementPolicy` | string | `"Parallel"` | Pod management policy for StatefulSet |
| `terminationGracePeriodSeconds` | string | `""` | Seconds pod needs to terminate gracefully |
| `lifecycleHooks` | object | `{}` | LifecycleHooks for additional configuration at startup |
| `dnsPolicy` | string | `""` | DNS Policy for pod |
| `dnsConfig` | object | `{}` | DNS Configuration for pod |
| `enableServiceLinks` | boolean | `true` | Enable Kubernetes service links in pod spec |

---

### Pod Scheduling Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `podAffinityPreset` | string | `""` | Pod affinity preset (soft or hard) |
| `podAntiAffinityPreset` | string | `"soft"` | Pod anti-affinity preset (soft or hard) |
| `nodeAffinityPreset.type` | string | `""` | Node affinity preset type (soft or hard) |
| `nodeAffinityPreset.key` | string | `""` | Node label key to match |
| `nodeAffinityPreset.values` | array | `[]` | Node label values to match |
| `affinity` | object | `{}` | Affinity for pod assignment |
| `nodeSelector` | object | `{}` | Node labels for pod assignment |
| `tolerations` | array | `[]` | Tolerations for pod assignment |
| `topologySpreadConstraints` | array | `[]` | Topology spread constraints for pod assignment |
| `priorityClassName` | string | `""` | Pods' Priority Class Name |
| `schedulerName` | string | `""` | Use alternate scheduler (e.g., "stork") |

---

### Service Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `service.type` | string | `"ClusterIP"` | Kubernetes service type |
| `service.http.enabled` | boolean | `true` | Enable HTTP port on service |
| `service.ports.http` | number | `80` | Keycloak HTTP service port |
| `service.ports.https` | number | `443` | Keycloak HTTPS service port |
| `service.nodePorts.http` | string | `""` | Node port for HTTP (30000-32767) |
| `service.nodePorts.https` | string | `""` | Node port for HTTPS (30000-32767) |
| `service.extraPorts` | array | `[]` | Extra ports to expose on service |
| `service.sessionAffinity` | string | `"None"` | Session affinity (ClientIP or None) |
| `service.sessionAffinityConfig` | object | `{}` | Additional settings for sessionAffinity |
| `service.clusterIP` | string | `""` | Service clusterIP IP |
| `service.loadBalancerIP` | string | `""` | LoadBalancer IP (cloud specific) |
| `service.loadBalancerSourceRanges` | array | `[]` | Addresses allowed when service is LoadBalancer |
| `service.externalTrafficPolicy` | string | `"Cluster"` | Enable client source IP preservation |
| `service.annotations` | object | `{}` | Additional annotations for service |
| `service.headless.annotations` | object | `{}` | Annotations for headless service |
| `service.headless.extraPorts` | array | `[]` | Extra ports to expose on headless service |

---

### Ingress Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ingress.enabled` | boolean | `false` | Enable ingress record generation |
| `ingress.pathType` | string | `"ImplementationSpecific"` | Ingress path type |
| `ingress.apiVersion` | string | `""` | Force Ingress API version (auto-detected if not set) |
| `ingress.hostname` | string | `"keycloak.local"` | Default hostname for ingress |
| `ingress.ingressClassName` | string | `""` | IngressClass to use |
| `ingress.controller` | string | `"default"` | Ingress controller type (default or gce) |
| `ingress.path` | string | `"{{ .Values.httpRelativePath }}"` | Default path for ingress record |
| `ingress.servicePort` | string | `"http"` | Backend service port to use |
| `ingress.annotations` | object | `{}` | Additional ingress annotations |
| `ingress.labels` | object | `{}` | Additional labels for Ingress resource |
| `ingress.tls` | boolean | `false` | Enable TLS for ingress hostname |
| `ingress.selfSigned` | boolean | `false` | Create self-signed TLS secret using Helm |
| `ingress.extraHosts` | array | `[]` | Additional hostname(s) for ingress |
| `ingress.extraPaths` | array | `[]` | Additional paths under main host |
| `ingress.extraTls` | array | `[]` | TLS configuration for additional hostnames |
| `ingress.secrets` | array | `[]` | Custom TLS certificates as secrets |
| `ingress.extraRules` | array | `[]` | Additional rules for ingress |

---

### Network Policy Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `networkPolicy.enabled` | boolean | `true` | Create NetworkPolicy |
| `networkPolicy.allowExternal` | boolean | `true` | Allow external connections (no label requirement) |
| `networkPolicy.allowExternalEgress` | boolean | `true` | Allow pod to access any range of port and destinations |
| `networkPolicy.addExternalClientAccess` | boolean | `true` | Allow access from pods with client label "true" |
| `networkPolicy.kubeAPIServerPorts` | array | `[443, 6443, 8443]` | List of possible kube-apiserver endpoints |
| `networkPolicy.extraIngress` | array | `[]` | Extra ingress rules to add |
| `networkPolicy.extraEgress` | array | `[]` | Extra egress rules to add |
| `networkPolicy.ingressPodMatchLabels` | object | `{}` | Labels to match for traffic from other pods |
| `networkPolicy.ingressNSMatchLabels` | object | `{}` | Labels to match for traffic from other namespaces |
| `networkPolicy.ingressNSPodMatchLabels` | object | `{}` | Pod labels to match for traffic from other namespaces |

---

### ServiceAccount Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `serviceAccount.create` | boolean | `true` | Create ServiceAccount |
| `serviceAccount.name` | string | `""` | ServiceAccount name (auto-generated if not set) |
| `serviceAccount.annotations` | object | `{}` | Additional Service Account annotations |
| `serviceAccount.automountServiceAccountToken` | boolean | `true` | Automount service account token |
| `serviceAccount.extraLabels` | object | `{}` | Additional Service Account labels |

---

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pdb.create` | boolean | `true` | Enable/disable Pod Disruption Budget |
| `pdb.minAvailable` | string | `""` | Minimum number/percentage of pods that should remain scheduled |
| `pdb.maxUnavailable` | string | `""` | Maximum number/percentage of pods that may be unavailable |

---

### Autoscaling Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `autoscaling.vpa.enabled` | boolean | `false` | Enable VPA for Keycloak pods |
| `autoscaling.vpa.annotations` | object | `{}` | Annotations for VPA resource |
| `autoscaling.vpa.controlledResources` | array | `[]` | Resources VPA can control (cpu, memory) |
| `autoscaling.vpa.maxAllowed` | object | `{}` | VPA max allowed resources for pod |
| `autoscaling.vpa.minAllowed` | object | `{}` | VPA min allowed resources for pod |
| `autoscaling.vpa.updatePolicy.updateMode` | string | `"Auto"` | Autoscaling update policy mode |
| `autoscaling.hpa.enabled` | boolean | `false` | Enable HPA for Keycloak pods |
| `autoscaling.hpa.minReplicas` | number | `1` | Minimum number of replicas |
| `autoscaling.hpa.maxReplicas` | number | `11` | Maximum number of replicas |
| `autoscaling.hpa.targetCPU` | string | `""` | Target CPU utilization percentage |
| `autoscaling.hpa.targetMemory` | string | `""` | Target Memory utilization percentage |
| `autoscaling.hpa.behavior.scaleUp.stabilizationWindowSeconds` | number | `120` | Stabilization window when scaling up |
| `autoscaling.hpa.behavior.scaleUp.selectPolicy` | string | `"Max"` | Policy priority when scaling up |
| `autoscaling.hpa.behavior.scaleUp.policies` | array | `[]` | HPA scaling policies when scaling up |
| `autoscaling.hpa.behavior.scaleDown.stabilizationWindowSeconds` | number | `300` | Stabilization window when scaling down |
| `autoscaling.hpa.behavior.scaleDown.selectPolicy` | string | `"Max"` | Policy priority when scaling down |
| `autoscaling.hpa.behavior.scaleDown.policies` | array | `[{type: Pods, value: 1, periodSeconds: 300}]` | HPA scaling policies when scaling down |

---

### Metrics Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `metrics.enabled` | boolean | `false` | Enable exposing Keycloak metrics |
| `metrics.service.ports.metrics` | number | `9000` | Metrics service port |
| `metrics.service.annotations` | object | `{prometheus.io/scrape: "true"}` | Annotations for metrics endpoints |
| `metrics.service.extraPorts` | array | `[]` | Additional ports for metrics service |
| `metrics.serviceMonitor.enabled` | boolean | `false` | Create Prometheus Operator ServiceMonitor |
| `metrics.serviceMonitor.namespace` | string | `""` | Namespace where Prometheus is running |
| `metrics.serviceMonitor.annotations` | object | `{}` | Additional annotations for ServiceMonitor |
| `metrics.serviceMonitor.labels` | object | `{}` | Extra labels for ServiceMonitor |
| `metrics.serviceMonitor.jobLabel` | string | `""` | Job name label for Prometheus |
| `metrics.serviceMonitor.honorLabels` | boolean | `false` | Choose metric's labels on collisions with target labels |
| `metrics.serviceMonitor.tlsConfig` | object | `{}` | TLS configuration for scrape endpoints |
| `metrics.serviceMonitor.interval` | string | `""` | Interval at which metrics should be scraped |
| `metrics.serviceMonitor.scrapeTimeout` | string | `""` | Timeout after which scrape is ended |
| `metrics.serviceMonitor.metricRelabelings` | array | `[]` | Additional relabeling of metrics |
| `metrics.serviceMonitor.relabelings` | array | `[]` | General relabeling |
| `metrics.serviceMonitor.selector` | object | `{}` | Prometheus instance selector labels |
| `metrics.prometheusRule.enabled` | boolean | `false` | Create PrometheusRule for alerting |
| `metrics.prometheusRule.namespace` | string | `""` | Namespace where Prometheus is running |
| `metrics.prometheusRule.labels` | object | `{}` | Additional labels for PrometheusRule |
| `metrics.prometheusRule.groups` | array | `[]` | Alert rule groups |

---

### Keycloak Config CLI Parameters

> **Why the tag lags `appVersion`**: keycloak-config-cli tags are `<config-cli-version>-<keycloak-version>`, and upstream has not published a 26.6.x or 26.7.x build — `6.5.1-26.5.5` is the newest tag that exists. keycloak-config-cli [supports the latest four Keycloak releases](https://github.com/adorsys/keycloak-config-cli#compatibility-with-keycloak), and this pin is verified against the 26.7.0 server (initial import and idempotent re-import both succeed). Check [quay.io](https://quay.io/repository/adorsys/keycloak-config-cli?tab=tags) before changing it — a tag matching `appVersion` may not exist.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `keycloakConfigCli.enabled` | boolean | `false` | Enable keycloak-config-cli job |
| `keycloakConfigCli.image.registry` | string | `"quay.io"` | Config CLI image registry |
| `keycloakConfigCli.image.repository` | string | `"adorsys/keycloak-config-cli"` | Config CLI image repository |
| `keycloakConfigCli.image.tag` | string | `"6.5.1-26.5.5"` | Config CLI image tag |
| `keycloakConfigCli.image.digest` | string | `""` | Config CLI image digest |
| `keycloakConfigCli.image.pullPolicy` | string | `"IfNotPresent"` | Config CLI image pull policy |
| `keycloakConfigCli.image.pullSecrets` | array | `[]` | Config CLI image pull secrets |
| `keycloakConfigCli.annotations` | object | `{}` | Annotations for job |
| `keycloakConfigCli.command` | array | `[]` | Command for running container |
| `keycloakConfigCli.args` | array | `[]` | Args for running container |
| `keycloakConfigCli.automountServiceAccountToken` | boolean | `true` | Mount Service Account token |
| `keycloakConfigCli.hostAliases` | array | `[]` | Job pod host aliases |
| `keycloakConfigCli.resourcesPreset` | string | `"small"` | Resource preset for config CLI |
| `keycloakConfigCli.resources` | object | `{}` | Container resource requests and limits |
| `keycloakConfigCli.containerSecurityContext.enabled` | boolean | `true` | Enable Security Context |
| `keycloakConfigCli.containerSecurityContext.runAsUser` | number | `1001` | runAsUser setting |
| `keycloakConfigCli.containerSecurityContext.runAsGroup` | number | `1001` | runAsGroup setting |
| `keycloakConfigCli.containerSecurityContext.runAsNonRoot` | boolean | `true` | Run as non-root |
| `keycloakConfigCli.containerSecurityContext.readOnlyRootFilesystem` | boolean | `true` | Read-only root filesystem |
| `keycloakConfigCli.podSecurityContext.enabled` | boolean | `true` | Enable pod Security Context |
| `keycloakConfigCli.podSecurityContext.fsGroup` | number | `1001` | Pod fsGroup |
| `keycloakConfigCli.backoffLimit` | number | `1` | Number of retries before marking Job failed |
| `keycloakConfigCli.podLabels` | object | `{}` | Pod extra labels |
| `keycloakConfigCli.podAnnotations` | object | `{}` | Pod annotations |
| `keycloakConfigCli.nodeSelector` | object | `{}` | Node labels for pod assignment |
| `keycloakConfigCli.tolerations` | array | `[]` | Tolerations for pod assignment |
| `keycloakConfigCli.availabilityCheck.enabled` | boolean | `true` | Wait until Keycloak is available |
| `keycloakConfigCli.availabilityCheck.timeout` | string | `""` | Timeout for availability check (default 120s) |
| `keycloakConfigCli.extraEnvVars` | array | `[]` | Additional environment variables |
| `keycloakConfigCli.extraEnvVarsCM` | string | `""` | ConfigMap with extra env vars |
| `keycloakConfigCli.extraEnvVarsSecret` | string | `""` | Secret with extra env vars |
| `keycloakConfigCli.extraVolumes` | array | `[]` | Extra volumes to add to job |
| `keycloakConfigCli.extraVolumeMounts` | array | `[]` | Extra volume mounts |
| `keycloakConfigCli.initContainers` | array | `[]` | Additional init containers |
| `keycloakConfigCli.sidecars` | array | `[]` | Additional sidecar containers |
| `keycloakConfigCli.configuration` | object | `{}` | Realms configuration (JSON/YAML) |
| `keycloakConfigCli.existingConfigmap` | string | `""` | Existing ConfigMap with configuration |
| `keycloakConfigCli.cleanupAfterFinished.enabled` | boolean | `false` | Enable cleanup for finished jobs |
| `keycloakConfigCli.cleanupAfterFinished.seconds` | number | `600` | TTL seconds after finished |

---

### Default Init Containers Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `defaultInitContainers.prepareWriteDirs.enabled` | boolean | `true` | Enable init container that copies writable directories |
| `defaultInitContainers.prepareWriteDirs.containerSecurityContext.enabled` | boolean | `true` | Enable Security Context |
| `defaultInitContainers.prepareWriteDirs.containerSecurityContext.runAsUser` | number | `1001` | runAsUser setting |
| `defaultInitContainers.prepareWriteDirs.containerSecurityContext.runAsGroup` | number | `1001` | runAsGroup setting |
| `defaultInitContainers.prepareWriteDirs.containerSecurityContext.runAsNonRoot` | boolean | `true` | Run as non-root |
| `defaultInitContainers.prepareWriteDirs.containerSecurityContext.readOnlyRootFilesystem` | boolean | `true` | Read-only root filesystem |
| `defaultInitContainers.prepareWriteDirs.resourcesPreset` | string | `"nano"` | Resource preset for init container |
| `defaultInitContainers.prepareWriteDirs.resources` | object | `{}` | Resource requests and limits |

---

### PostgreSQL Parameters (Subchart)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `postgresql.enabled` | boolean | `true` | Deploy PostgreSQL subchart |
| `postgresql.auth.postgresPassword` | string | `""` | PostgreSQL admin password |
| `postgresql.auth.username` | string | `"keycloak"` | PostgreSQL username |
| `postgresql.auth.password` | string | `""` | PostgreSQL user password |
| `postgresql.auth.database` | string | `"keycloak"` | PostgreSQL database name |
| `postgresql.auth.existingSecret` | string | `""` | Name of existing secret for PostgreSQL credentials |
| `postgresql.auth.secretKeys.userPasswordKey` | string | `"password"` | Key in existing secret for user password |
| `postgresql.architecture` | string | `"standalone"` | PostgreSQL architecture (standalone or replication) |
| `postgresql.primary.persistence.enabled` | boolean | `true` | Enable PostgreSQL persistence |
| `postgresql.primary.persistence.size` | string | `"8Gi"` | PostgreSQL PVC size |

---

### External Database Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `externalDatabase.host` | string | `""` | External database host (required if postgresql.enabled=false) |
| `externalDatabase.port` | number | `5432` | External database port |
| `externalDatabase.user` | string | `"keycloak"` | External database username |
| `externalDatabase.password` | string | `""` | External database password |
| `externalDatabase.database` | string | `"keycloak"` | External database name |
| `externalDatabase.schema` | string | `"public"` | External database schema |
| `externalDatabase.existingSecret` | string | `""` | Existing secret with database credentials |
| `externalDatabase.existingSecretUserKey` | string | `""` | Key in existing secret containing database user |
| `externalDatabase.existingSecretPasswordKey` | string | `""` | Key in existing secret containing database password |
| `externalDatabase.annotations` | object | `{}` | Additional annotations for external database secret |
| `externalDatabase.extraParams` | string | `""` | Additional JDBC connection parameters |

---

## Example Configurations

### High Availability Setup

```yaml
replicaCount: 3

cache:
  enabled: true
  stack: kubernetes

postgresql:
  architecture: replication
  readReplicas:
    replicaCount: 2

ingress:
  enabled: true
  hostname: keycloak.example.com
  tls: true
```

### External Database

```yaml
postgresql:
  enabled: false

externalDatabase:
  host: postgres.example.com
  port: 5432
  user: keycloak
  password: your-password
  database: keycloak
```

### Custom Resources

```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 2Gi
```

## Security Considerations

- The chart runs as non-root user (UID 1001) by default
- `readOnlyRootFilesystem` is automatically enabled for the pre-built `-optimized`/`-debug` images and disabled for flexible images (which need a writable filesystem for auto-build)
- The `-optimized` variant is the hardened default for production: distroless base, no shell, 0-10 known CVEs. Prefer it unless you need runtime SPI loading
- Network policies restrict traffic by default
- Passwords are passed via `secretKeyRef` environment variables (Keycloak does not support `_FILE` suffix env vars natively)

## Upgrading

### To 1.5.0

- **New**: `extraDeploy` is now rendered. The value was documented before but nothing deployed it, so any objects you had listed there are created on upgrade. Each item is rendered with `tpl`, so it can use `{{ include "keycloak.fullname" . }}` and other templates.
- **Why**: Keycloak recommends exposing only `/realms/` and `/resources/` publicly, and keeping `/admin/` off the public proxy. With `extraDeploy`, a second Ingress can serve `/admin` and `/realms/master` behind `nginx.ingress.kubernetes.io/whitelist-source-range`, while `ingress.path` serves the public paths.
- **Unchanged**: No other values were added, renamed or removed, and the default image is unchanged.

### To 1.4.2

- **Registry move**: the default image is now `ghcr.io/sammyeby/keycloak` (was `ghcr.io/bysamio/keycloak`). The PostgreSQL subchart is `2.3.2`, which makes the same move for its image, and comes from `oci://ghcr.io/sammyeby/charts`. SamSoft now publishes these charts and images under `ghcr.io/sammyeby`. Every existing version was copied there with an identical digest, so the same image runs. `ghcr.io/bysamio` keeps the versions it has but gets no new ones.
- **Action**: if you set `image.repository: bysamio/keycloak`, change it to `sammyeby/keycloak` to keep receiving updates. No values were added, renamed or removed.

### To 1.4.1

- **Security**: Default Keycloak image updated to `26.7.4`, an upstream security release that fixes six Keycloak CVEs. They include `CVE-2026-17526` (the `impersonation` role can impersonate a realm administrator) and `CVE-2026-79651` (unauthenticated denial of service via unbounded locale caching). The other four are `CVE-2026-90997`, `CVE-2026-74909`, `CVE-2026-19607` and `CVE-2026-18212`. See the [upstream release notes](https://github.com/keycloak/keycloak/releases/tag/26.7.4). **Upgrading is strongly recommended.**
- **Security**: The `26.7.4` image adds a Bouncy Castle `1.86` overlay for `CVE-2026-8763` (CRITICAL, name constraints bypass) and `CVE-2026-13506` (HIGH, ASN.1 denial of service), because upstream `26.7.4` still ships the affected `1.84`. It keeps the Netty `4.1.138.Final` and OpenTelemetry `1.62.0` overlays. See the [image release notes](https://github.com/sammyeby/images/blob/main/keycloak/README.md#vulnerability-scanning).
- **Unchanged**: No values were added, renamed or removed. `keycloakConfigCli.image.tag` stays at `6.5.1-26.5.5`, because upstream still publishes no 26.6.x/26.7.x build. Its compatibility note still records verification against the **26.7.0** server. The idempotent re-import check has not been re-run against 26.7.4.

### To 1.4.0

- **Security**: Default Keycloak image updated to `26.7.3`. This closes `CVE-2026-18963` (CRITICAL) — unauthenticated account takeover via the reset-credentials flow bypass — which is present in `26.7.0` and fixed upstream in `26.7.2`. **Upgrading is strongly recommended**, and there is no configuration workaround.
- **Security**: The `26.7.3` image also drops the Jackson and pgJDBC overlays that `26.7.0` carried, because upstream now ships Jackson `2.21.5` and pgJDBC `42.7.13` — newer than what those overlays supplied. It adds a Netty `4.1.138.Final` overlay for `CVE-2026-75595` (CRITICAL, `netty-handler`) and retains the OpenTelemetry `1.62.0` overlay for `CVE-2026-45292`. See the [image release notes](https://github.com/sammyeby/images/blob/main/keycloak/README.md#vulnerability-scanning).
- **Security**: The `-optimized` and `-debug` variants moved from a Debian 12 distroless base to Debian 13, which scans clean where the Debian 12 base carried fixable `libexpat1` and `liblcms2` findings that distroless cannot patch in.
- **Unchanged**: `keycloakConfigCli.image.tag` stays at `6.5.1-26.5.5`. Upstream still publishes no 26.6.x/26.7.x build. Note that its compatibility note records verification against the **26.7.0** server, not 26.7.3; keycloak-config-cli supports the latest four Keycloak releases, so 26.7.3 is within the supported window, but the idempotent-re-import check has not been re-run against it.

### To 1.3.0

- **Security**: Default Keycloak image updated to `26.7.0`. This image overlays Jackson Core/Databind `2.21.4`, pgJDBC `42.7.12`, and OpenTelemetry `1.62.0` over the upstream server libraries to fix `GHSA-r7wm-3cxj-wff9`, `CVE-2026-54512`, `CVE-2026-54513`, `CVE-2026-54291`, and to retain the `CVE-2026-45292` mitigation. See the [image release notes](https://github.com/sammyeby/images/blob/main/keycloak/README.md#vulnerability-scanning).
- **Fix**: `-debug` image tags are now recognised as pre-built distroless images, the same as `-optimized`. Previously a `-debug` tag was treated as a flexible image, which injected the `prepare-write-dirs` init container that calls `/bin/sh` — a path the distroless base does not have, so the pod never started. Debug tags now run `start --optimized`, skip that init container, and keep `readOnlyRootFilesystem`.
- **Fix**: the floating `optimized` and `debug` tags are detected too. Previously only tags containing `-optimized` matched, so `image.tag: optimized` silently got flexible-image behaviour.
- **Unchanged**: `keycloakConfigCli.image.tag` stays at `6.5.1-26.5.5`. No 26.6.x/26.7.x build is published upstream, and this one is verified against the 26.7.0 server — see the note under [Keycloak Config CLI Parameters](#keycloak-config-cli-parameters).
- **Behaviour change (upstream, Keycloak 26.7)**: Keycloak now opens its HTTP and management ports while bootstrapping is still in progress. This chart's readiness probe already targets `/health/ready`, so rollouts are unaffected. To restore the previous behaviour, append the flag to the startup args:

  ```yaml
  extraStartupArgs: |
    - --server-async-bootstrap=false
  ```

- **Behaviour change (upstream, Keycloak 26.7)**: the default shutdown timeout increased from 1s to 10s, and clustered deployments now wait for cache rebalancing before exiting. This fits inside Kubernetes' default 30s grace period; raise `terminationGracePeriodSeconds` if you have shortened it.
- **Removed (upstream, Keycloak 26.7)**: the `view-system` admin role was removed for security reasons. Full server information now requires a `master` realm user with `manage-realm`. Identity Provider aliases are also immutable after creation via the Admin REST API.

### To 1.2.4

- **Security**: `keycloakConfigCli` image updated to `6.5.1-26.5.5`, pinning to the Keycloak 26.5.5 baseline (matches this chart's Keycloak 26.x line). Notable upstream fixes: CVE-2026-24400, GHSA-72hv-8253-57qq, CVE-2025-11226, CVE-2026-1225, CVE-2025-48924, CVE-2025-53864, CVE-2025-66453, plus a fix for LDAP default-mapper deletion and FGAP authorization resource handling.
- **New**: keycloak-config-cli now supports x509 client certificate authentication (mTLS) via `keycloak.tls.*` properties.

### To 1.2.3

- **Security**: Default Keycloak image updated to `26.6.3`.

### To 1.2.2

- **Security**: Default Keycloak image updated to `26.6.2`.
- **Security**: PostgreSQL dependency updated to `2.3.1`, which defaults to `17.10-alpine`.

### To 1.2.0

- **Breaking**: `hostnameStrict` default restored to `true` (Keycloak's own default). If you relied on `hostnameStrict: false` from 1.1.0, set it explicitly.
- **New**: `hostname` value added. `KC_HOSTNAME` is resolved automatically: `hostname` > `ingress.hostname` > empty. Without a hostname and `hostnameStrict: true`, Keycloak refuses to start — this is intentional.

### To 1.1.0

- **Fix**: `usePasswordFiles` no longer sets `KC_BOOTSTRAP_ADMIN_PASSWORD_FILE` and `KC_DB_PASSWORD_FILE` env vars, which are not supported by vanilla/hardened Keycloak images (that convention is Bitnami-specific). Passwords are now always passed via `secretKeyRef`. The default for `usePasswordFiles` changed from `true` to `false`.
- **Fix**: `readOnlyRootFilesystem` is now automatically set to `false` for flexible images (auto-build at startup requires writable filesystem). Optimized images retain the configured value (default `true`). The `lib` emptyDir is mounted at `/opt/keycloak/lib` for flexible images, with the init container copying original contents before the main container starts.
- **Change**: `keycloakConfigCli` image switched from `bitnami/keycloak-config-cli` to `adorsys/keycloak-config-cli` (the upstream project).

### To 1.0.0

Initial release. No upgrade path required.

## Troubleshooting

### Pod fails to start with optimized image

Ensure you're not setting build-time environment variables like `KC_FEATURES` with optimized images. These images are pre-built.

Runtime SPI JARs mounted into `/opt/keycloak/providers` are also ignored by the `-optimized`/`-debug` variants — they only load providers baked in at build time. Use the flexible tag (`26.7.4`) for runtime provider loading, or build your own image on top of `26.7.4-optimized`.

### Getting a shell in a distroless pod

The `-optimized` variant intentionally ships no shell. Deploy the debug variant temporarily — it is the same build on a `distroless:debug-nonroot` base:

```bash
helm upgrade keycloak ./keycloak --reuse-values --set image.tag=26.7.4-debug
kubectl exec -it <keycloak-pod> -c keycloak -- /busybox/sh
```

Roll back to `26.7.4-optimized` once you are done.

### Database connection issues

Check that PostgreSQL is running and the credentials match:

```bash
kubectl get pods -l app.kubernetes.io/component=primary
kubectl logs <keycloak-pod> -c keycloak
```

## License

This chart is licensed under the Apache 2.0 License.

## Links

- [Keycloak Documentation](https://www.keycloak.org/documentation)
- [SamSoft Images Repository](https://github.com/sammyeby/images)
- [SamSoft Charts Repository](https://github.com/sammyeby/charts)
