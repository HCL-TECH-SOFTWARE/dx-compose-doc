# Installing DX Compose

This topic provides information on how to install HCL Digital Experience (DX) Compose.

## Install commands

The following are install commands that are used to deploy DX Compose 9.5 Helm Charts.

Before enabling WebEngine, review the [LTPA provisioning options](preparation/optional_tasks/optional_configure_ltpa_key.md). Helm automatically provisions a deployment-specific pair by default on first install and first migration from image-baked keys. If you use a custom LTPA Secret, create it in the release namespace before installing or upgrading. To consume LTPA keys from shared configuration, follow the instructions in the LTPA guide.

!!!important
    Modification to any files (chart.yaml, templates, crds) in hcl-dx-deployment-vX.X.X\_XXXXXXXX-XXXX.tar.gz, except custom-values.yaml or values.yaml, is not supported.

To run the installation of your prepared configurations using Helm, use the following command:

```
# Helm install command
helm install -n my-namespace -f path/to/your/custom-values.yaml your-release-name path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz
```

-   The `my-namespace` is the namespace where your HCL Digital Experience Compose 9.5 deployment is installed to.
-   The `-f path/to/your/custom-values.yaml` must point to the custom-values.yaml you have created, which contains all deployment configuration.
-   `your-release-name` is the Helm release name and prefixes all resources created in that installation, such as Pods, Services, and others.
-   path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz is the HCL Digital Experience Compose 9.5 Helm Chart that you have extracted as described earlier in the planning and preparation steps.

After a successful deployment, Helm responds with the following message:

```
    NAME: dx
    LAST DEPLOYED: Thu Jun 17 14:27:58 2021
    NAMESPACE: my-namespace
    STATUS: deployed
    REVISION: 1
    TEST SUITE: None
```

## Default URLs post installation

During the configuration process, you might need the following URLs to access different administration user interfaces.

Use the following default URL to access HCL Digital Experience Compose (WebEngine and WCM):

-   **HCL Digital Experience Compose (WebEngine and WCM)**

    https://yourserver/wps/portal

-   **HCL Digital Experience Compose (WebEngine Administration Center)**

    https://yourserver/adminCenter

## (Optional) Automated host extraction

As described in the [Configuring networking](../kubernetes_deployment/preparation/mandatory_tasks/prepare_configure_networking.md) topic, there are instances wherein you do not know the resulting external IP or FQDN for your deployment and the host value is empty. In that case, run a Helm upgrade command, and it automatically polls HAProxy and extracts the IP or FQDN values. The Helm Chart logic then populates all application configurations with the correct settings.

An example is provided below. You may use the following Helm upgrade command to trigger the automated host extraction:

```
# Helm upgrade command
helm upgrade -n my-namespace -f path/to/your/custom-values.yaml your-release-name path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz
```

## Installing with the sample values file

For WebEngine-related configurations, use the sample values file provided inside the Helm chart. The sample values file is located in the unpacked chart directory under `values-samples/webEngine/webEngine-sample.yaml`. This file disables Core and enables the WebEngine container, and serves as a starting point for a custom WebEngine configuration.

To install the Helm chart with the sample values file, add it as an additional argument to the `helm install` command. For example:

```sh
helm install -n <NAMESPACE> <RELEASE-NAME> path/to/the/dx-chart -f <your-existing-custom-values-file> -f webEngine-sample.yaml
```

## HCLSoftware U learning materials

!!!note
	Access HCLSoftware U resources for free. [Log in](https://hclsoftwareu.hcl-software.com/login-page){target="_blank"} or [Sign up](https://hclsoftwareu.hcl-software.com/hclsoftwareu-signup){target="_blank"} to get started. If you have further questions, [Contact us](https://hclsoftwareu.hcl-software.com/contactus){target="_blank"} or check the [FAQ](https://hclsoftwareu.hcl-software.com/frequently-asked-questions){target="_blank"}.


For an introduction and a demo on DX deployment, go to [Deployment for Beginners](https://hclsoftwareu.hcl-software.com/component/axs/?view=sso_config&id=4&forward=https%3A%2F%2Fhclsoftwareu.hcl-software.com%2Fcourses%2Flesson%2F%3Fid%3D1479){target="_blank"}. Several deployment options are provided in the course.
