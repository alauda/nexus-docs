---
title: "Instance Deployment"
description: "Subscribe to the operator and deploy an Alauda Toolchain Artifact Repository E1 instance."
weight: 200
---

This document describes the subscription of Nexus Operator and the functionality for deploying Nexus instances.

::: danger Pod Security Admission Level Restrictions

The Pod Security Admission (PSA) Level requirements for Nexus deployment depend on the storage method used:

1. **HostPath Storage**: The PSA Level **must be configured as `Privileged`**, because `hostPath` volumes are not allowed under the `Restricted` policy.

2. **PVC or StorageClass Storage**: Nexus **can be deployed** under the `Restricted` PSA level.

PSA levels supported by each deployment template:

| Deployment Template  | Supported PSA Levels             |
| -------------------- | -------------------------------- |
| Quick Start Template | Privileged                       |
| Production Template  | Privileged, Baseline, Restricted |

:::

## Prerequisites

- This document applies to Nexus 3.76 and above versions provided by the platform. It is decoupled from the platform based on technologies such as Operator.
- Please ensure that Nexus Operator has been deployed (subscribed) in the target cluster, meaning the Nexus Operator is ready to create instances.

## Deployment Planning

Nexus supports various resource configurations to accommodate different customer scenarios. In different scenarios, the required resources and configurations may vary significantly. Therefore, this section describes what aspects need to be considered in deployment planning before deploying Nexus instances, and what the impact of decision points is, to help users make subsequent specific instance deployments based on this information.

### Basic Information

1. The Nexus Operator provided by the platform is based on the community's official Nexus Chart, with enhanced enterprise capabilities such as security vulnerability fixes. It is fully compatible with the community version in terms of functionality, and in terms of user experience, it enhances the convenience of Nexus deployment through optional, customizable templates and other methods.

## Instance Deployment

### Deploying from the `Quick Start Template`

This template is used to quickly create a lightweight Nexus instance, suitable for development and testing scenarios, not recommended for production environments.

- Compute resources: 2 CPU cores, 4 Gi memory
- Storage: Use node local storage, configure the storage node IP and path
- Network access: Use NodePort to access the service, share the node IP with storage, and specify the port

Complete the deployment by filling in the relevant information according to the template prompts.

### Deploying from the `Production Template` Template

This template is used to quickly create a Production Nexus instance, suitable for production scenarios, recommended for production environments.

- Compute resources: 4 CPU cores, 8 Gi memory
- Storage: Use PVC storage, configure the storage class
- Network access: Use Domain to access the service over HTTP or HTTPS, exposed through Ingress or Gateway API. For Gateway API, a `Gateway` must be created in the instance namespace in advance, see [Gateway API Access](#gateway-api-access). For HTTPS with Ingress, select a TLS Secret or leave it empty to use the default certificate of the Ingress controller; with Gateway API, TLS is terminated by an `HTTPS` listener of the `Gateway`.

Complete the deployment by filling in the relevant information according to the template prompts.

### Deploying from YAML

#### Resource Configuration

Nexus is deployed using StatefulSet, containing 4 containers: 1 business container and 3 logging containers. When configuring resources, focus on the resources used by the business container, while the logging containers can be deployed with default configurations.

```yaml
spec:
  helmValues:
    statefulset:
      container:
        resources:
          requests:
            cpu: 2
            memory: "4Gi"
          limits:
            cpu: 4
            memory: "8Gi"
```

For more information, refer to [Resource description in SonarQube Chart](https://github.com/sonatype/nxrm3-ha-repository/blob/76.0.0/nxrm-ha/values.yaml#L95)

#### Network Configuration \{#network-configuration}

Network configurations are categorized into three types:

- Network configuration based on ingress
- Network configuration based on Gateway API
- Network configuration based on NodePort

##### Ingress Access

Network configuration based on ingress supports both https and http protocols. An ingress controller needs to be deployed in the cluster in advance.

```yaml
spec:
  helmValues:
    service:
      nexus:
        enabled: true
        type: ClusterIP
    ingress:
      enabled: true
      host: test-ingress-http.example.com
      defaultRule: true
      tls:
        - secretName: "test-tls-cert"
          hosts:
            - test-ingress-https.example.com
```

##### Gateway API Access \{#gateway-api-access}

In clusters that expose services through Gateway API instead of Ingress, Nexus can be exposed through an `HTTPRoute` attached to an existing `Gateway`. No ingress controller is needed.

Prerequisites:

1. The cluster has the Gateway API CRDs and a Gateway controller (for example Envoy Gateway) installed, and a `GatewayClass` is available:

   ```bash
   kubectl get gatewayclass
   ```

2. A `Gateway` exists with a listener that accepts the Nexus domain name and allows routes from the instance namespace. A minimal example in the instance namespace:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: nexus-gateway
     namespace: <namespace>
   spec:
     gatewayClassName: <gateway-class>
     listeners:
       - name: http
         protocol: HTTP
         port: 80
         allowedRoutes:
           namespaces:
             from: Same
   ```

   For HTTPS, add an `HTTPS` listener that terminates TLS with a certificate `Secret`. TLS is configured on the `Gateway`, not on the instance.

Instance configuration:

```yaml
spec:
  helmValues:
    service:
      nexus:
        enabled: true
        type: ClusterIP
    ingress:
      enabled: false
    httpRoute:
      enabled: true
      parentRefs:
        - name: nexus-gateway
          # namespace: gateway-system # when the Gateway is in another namespace
          # sectionName: http         # attach to one listener only
      hostnames:
        - nexus.example.com
```

| Field | Description |
| --- | --- |
| `httpRoute.parentRefs` | Required. The `Gateway`(s) the `HTTPRoute` attaches to. `namespace` defaults to the instance namespace. |
| `httpRoute.hostnames` | Domain names to match. Defaults to `ingress.host` when empty. |
| `httpRoute.path` | Path prefix to route, `/` by default. |
| `httpRoute.timeouts` | Gateway API rule timeouts. Defaults to `request: "0s"`, which disables the total request timeout. Envoy-based Gateways otherwise end any request after 15 seconds, which breaks large downloads and slow proxy repository fetches. |
| `httpRoute.annotations`, `httpRoute.labels` | Extra metadata for the `HTTPRoute`. |

The `HTTPRoute` is named `<instance name>-nxrm-ha`. Check that it is accepted by the `Gateway`:

```bash
kubectl -n <namespace> get httproute <instance name>-nxrm-ha \
  -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status}{"\n"}{end}'
```

`Accepted=True` and `ResolvedRefs=True` are expected. Then point the domain name to the address of the `Gateway` (`kubectl -n <namespace> get gateway nexus-gateway`).

The `Production Template` provides the same option: select `Gateway API` as the network access method and choose a `Gateway` in the instance namespace. Select `HTTPS` as the protocol when the `Gateway` has an `HTTPS` listener for the domain name, so that the instance address (`externalURL`) uses `https`. To use a `Gateway` in another namespace, such as one shared by several products, configure `httpRoute.parentRefs` with its `namespace` as shown above; the `Gateway` listener must allow routes from the instance namespace.

The template builds the instance address as `<protocol>://<domain name>`, which assumes clients reach the `Gateway` on the default port (80 for HTTP, 443 for HTTPS). When clients use another port, for example a `Gateway` listener on port 8080 or a NodePort of the Envoy Service, include that port in `spec.externalURL`, either in the YAML shown in the confirmation step before the instance is created or by editing the instance afterwards:

```yaml
spec:
  externalURL: http://nexus.example.com:30080
```

`externalURL` is the access address recorded for the instance; it does not change how the `Gateway` routes traffic.

To move an existing instance from Ingress to Gateway API, see [Migrate an Existing Instance from Ingress to Gateway API](../howto/06_migrate_ingress_to_gateway.mdx).

##### NodePort Access

Network configuration based on NodePort:

```yaml
spec:
  helmValues:
    service:
      nexus:
        enabled: true
        nodePort: 30100
```

#### Storage Configuration \{#storage-configuration}

Storage configurations are mainly divided into three categories:

- Storage configuration based on StorageClass
- Storage configuration based on PVC
- Storage configuration based on HostPath

Storage configuration based on StorageClass:

```yaml
spec:
  helmValues:
    storageClass:
      name: <storage-class> ## StorageClass needs to be created in advance
    pvc:
      volumeClaimTemplate:
        enabled: true
      storage: 200Gi ## Adjust according to actual requirements
```

Storage configuration based on PVC:

```yaml
spec:
  helmValues:
    pvc:
      existingClaim: "nexus-pvc" ## PVC needs to be created in advance
```

Storage configuration based on HostPath:

```yaml
spec:
  helmValues:
    hostPath: /data/nexus ## Select the deployment node and specify the storage path

    statefulset:
      nodeSelector:
        kubernetes.io/hostname: node1 ## Select the deployment node
    nodeSelector:
      kubernetes.io/hostname: node1
```

### Admin Account Configuration

Write the prepared admin password into a secret. The default login username is `admin`.

Create a Secret, select the Opaque type, and add a `password` field in the configuration items:

```yaml
apiVersion: v1
data:
  password: <base64 encode password>
kind: Secret
metadata:
  name: nexus-password
type: Opaque
```

Specify it to Nexus through YAML:

```yaml
spec:
  helmValues:
    secret:
      nexusAdminSecret:
        enabled: true
        existingSecret: "nexus-password"
        secretKey: "password"
```

### Complete YAML Example

NodePort, HostPath, Admin account

```yaml
apiVersion: operator.alaudadevops.io/v1alpha1
kind: Nexus
metadata:
  name: gitlab
  namespace: aesfv-1-testns
spec:
  helmValues:
    secret:
      nexusAdminSecret:
        enabled: true
        existingSecret: aesfv-restore-source
        secretKey: password
      nexusSecret:
        enabled: true
        secretKeyfile: |
          {
            "active": "default",
            "keys": [
              {
                "id": "default",
                "key": "default-key"
              }
            ]
          }
    statefulset:
      container:
        resources:
          requests:
            cpu: 2
            memory: 4Gi
          limits:
            cpu: 4
            memory: 8Gi
        env:
          zeroDowntimeEnabled: true
      nodeSelector:
        kubernetes.io/hostname: node1
    service:
      nexus:
        enabled: true
        nodePort: 30100
    hostPath: /tmp/nexus
```

---

Sonatype and Nexus Repository are trademarks of Sonatype, Inc.

Alauda is an independent vendor. This product is not affiliated with, endorsed by, or sponsored by Sonatype, Inc. All trademarks are the property of their respective owners and are used here for identification purposes only.
