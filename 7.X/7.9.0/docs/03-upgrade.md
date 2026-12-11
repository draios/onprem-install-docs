# Upgrade

<br />

<!-- Include: ac:toc -->

<br />

## Overview

You can use the Installer to upgrade a Sysdig implementation. As with an install, you must:

- Meet the prerequisites.

- Download the values.yaml.

- Edit the values as indicated.

- Run the Installer.

The main difference is that you run it twice: once to discover the differences between the old and new versions, and the second time to deploy the new version.

As with installs, it can be used in airgapped or non-airgapped environments.

For more context, review the [Prerequisites](../README.md#prerequisites) and [Installation Options](../README.md#quickstart-install).

## Upgrade Steps

<br />

### Step 1 - Download the latest `values.yaml` template

Copy [examples/single-node/values.yaml](../examples/single-node/values.yaml) to your working directory as `values.yaml`.

<br />

### Step 2 - Configure `values.yaml` according to your environment

> [!WARNING]
> The following examples are only valid for versions >= 7.5.0
> For older versions, see the examples below.

#### Edit the following values (versions >= 7.5.0)

- `.global.size`
  - Specifies the size of the cluster. Size defines CPU, Memory, Disk, and Replicas. Valid options are:
    `small`, `medium` and `large`.

- `.global.quaypullsecret`
  - `quay.io` credentials provided with your Sysdig purchase confirmation mail.

- `.global.storageClassProvisioner`
  - The name of the storage class provisioner to use when creating the configured storageClassName parameter. If you do not use one of those two
  dynamic storage provisioners, then enter: hostPath and refer to the Advanced examples for how to configure static storage provisioning with this option. Valid options: `aws`, `gke`, `hostPath`.

- `.global.license`
  - Sysdig license key provided with your Sysdig purchase confirmation mail.

- `global.dnsName`
  - The domain name the Sysdig APIs will be served on.

- `global.collector.dnsName`
  - Domain name the Sysdig collector will be served on. When not configured it defaults to whatever is configured for `global.dnsName`. Set it under `global`, because the installer does not read a top-level `collector.dnsName`.

- `.global.ingressNetworking`
  - The networking construct used to expose the Sysdig API and collector. Options
  are:
    - `hostnetwork`: sets the hostnetworking in the ingress daemonset and opens
      host ports for api and collector. This does not create a Kubernetes service.
    - `loadbalancer`: creates a service of type loadbalancer and expects that
      your Kubernetes cluster can provision a load balancer with your cloud provider.
    - `nodeport`: creates a service of type nodeport. The node ports can be
      customized with:
      - `.global.ingressNetworkingInsecureApiNodePort`
      - `.global.ingressNetworkingApiNodePort`
      - `global.ingressNetworkingCollectorNodePort`

**NOTE**: If doing an airgapped install (see airgapped Installation Options), you would also edit the following values:

- `global.airgappedRegistryName`:
  The URL of the airgapped (internal) docker registry. This URL is used for
  installations where the Kubernetes cluster can not pull images directly from
  Quay.

- `global.airgappedRegistryPassword`:
  The password for the configured global.airgappedRegistryUsername. Ignore this
  parameter if the registry does not require authentication.

- `global.airgappedRegistryUsername`:
  The username for the configured global.airgappedRegistryName. Ignore this
  parameter if the registry does not require authentication.

> [!WARNING]
> The following examples are valid ONLY for version < 7.5.0

#### Edit the following values (versions < 7.5.0)

- [`scripts`](docs/configuration_parameters.md#scripts): Set this to
  `generate diff`. This setting will generate the differences between the
  installed environment and the upgrade version. The changes will be displayed
  in your terminal.
- [`size`](docs/configuration_parameters.md#size): Specifies the size of the
  cluster. Size defines CPU, Memory, Disk, and Replicas. Valid options are:
  small, medium and large.
- [`quaypullsecret`](docs/configuration_parameters.md#quaypullsecret):
  quay.io credentials provided with your Sysdig purchase confirmation mail.
- [`storageClassProvisioner`](docs/configuration_parameters.md#storageClassProvisioner):
  The name of the storage class provisioner to use when creating the
  configured storageClassName parameter. If you do not use one of those two
  dynamic storage provisioners, then enter: hostPath and refer to the Advanced
  examples for how to configure static storage provisioning with this option.
  Valid options: aws, gke, hostPath
- [`sysdig.license`](docs/configuration_parameters.md#sysdiglicense): Sysdig license key
  provided with your Sysdig purchase confirmation mail
- [`sysdig.dnsName`](docs/configuration_parameters.md#sysdigdnsName): The domain name
  the Sysdig APIs will be served on.
- [`sysdig.collector.dnsName`](docs/configuration_parameters.md#sysdigcollectordnsName):
  (OpenShift installs only) Domain name the Sysdig collector will be served on.
  When not configured it defaults to whatever is configured for sysdig.dnsName.
- [`sysdig.ingressNetworking`](docs/configuration_parameters.md#sysdigingressnetworking):
  The networking construct used to expose the Sysdig API and collector. Options
  are:

  - hostnetwork: sets the hostnetworking in the ingress daemonset and opens
    host ports for api and collector. This does not create a Kubernetes service.
  - loadbalancer: creates a service of type loadbalancer and expects that
    your Kubernetes cluster can provision a load balancer with your cloud provider.
  - nodeport: creates a service of type nodeport. The node ports can be
    customized with:

    - sysdig.ingressNetworkingInsecureApiNodePort
    - sysdig.ingressNetworkingApiNodePort
    - sysdig.ingressNetworkingCollectorNodePort

**NOTE**: If doing an airgapped install (see airgapped Installation Options), you
would also edit the following values:

- [`global.airgappedRegistryName`](docs/configuration_parameters.md#global.airgappedRegistryName):
  The URL of the airgapped (internal) docker registry. This URL is used for
  installations where the Kubernetes cluster can not pull images directly from
  Quay.
- [`global.airgappedRegistryPassword`](docs/configuration_parameters.md#global.airgappedRegistryPassword):
  The password for the configured global.airgappedRegistryUsername. Ignore this
  parameter if the registry does not require authentication.
- [`global.airgappedRegistryUsername`](docs/configuration_parameters.md#global.airgappedRegistryUsername):
  The username for the configured global.airgappedRegistryName. Ignore this
  parameter if the registry does not require authentication.

<br />

### Step 3 - Check differences with the old Sysdig environment

Run the Installer (if you are in airgapped environment make sure you follow instructions from installation on how to get the images to your airgapped registry)

```bash
./installer diff
```

<br />

### Step 4 (optional) - Execute a validation before deploying

Run the installer `deploy` in validation mode by adding the `--validate-only` flag. This runs all steps that lead to the deployment including a validation of the parameters but does not perform a deployment.
The validation consists of several checks on the parameters amongsts themselves and, in case of an upgrade, against the live objects in the cluster.

```shell
/home/user/installer-linux-amd64 deploy --validate-only
... [omitted lines]
I1110 20:47:53.471574   34260 deploy.go:246] validation stage:deploy passed
I1110 20:47:53.471611   34260 deploy.go:64] Validation passed - ready for deployment (no changes will be made to the cluster)
```

### Step 5 - Deploy Sysdig version

If you are fine with the differences displayed, then run:

```bash
./installer deploy
```

If you find differences that you want to preserve you should
look in the [Configuration Parameters](docs/configuration_parameters.md)
documentation for the configuration parameter that matches the difference
you intend preserving and update your values.yaml accordingly then repeat
step 3 until you are fine with the differences. Then set scripts to deploy
and run for the final time.

<br />
