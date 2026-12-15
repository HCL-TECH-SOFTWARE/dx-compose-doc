# Installing DX Compose

This topic describes how to install HCL Digital Experience (DX) Compose.

## Install commands

Use the following commands to deploy the HCL DX Compose 9.5 Helm charts.

Before you enable WebEngine, review the [Lightweight Third Party Authentication (LTPA) provisioning options](preparation/optional_tasks/optional_configure_ltpa_key.md). By default, Helm provisions a deployment-specific LTPA key pair during the first installation and the first migration from image-baked keys. If you use a custom LTPA Secret, create the Secret in the release namespace before you install or upgrade.

!!!important
    Modification to any files (`chart.yaml`, templates, `crds`) in `hcl-dx-deployment-vX.X.X\_XXXXXXXX-XXXX.tar.gz`, except `custom-values.yaml` or `values.yaml`, is not supported.

To install your prepared configuration by using Helm, run the following command:

```
# Helm install command
helm install -n my-namespace -f path/to/your/custom-values.yaml your-release-name path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz
```

- `my-namespace`: The namespace where your HCL DX Compose 9.5 deployment is installed.
- `path/to/your/custom-values.yaml`: The path to the `custom-values.yaml` file that you created, which contains all deployment configuration.
- `your-release-name`: The Helm release name. Helm uses the name as the prefix for all resources that the installation creates, such as Pods and Services.
- `path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz`: The HCL DX Compose 9.5 Helm chart that you extracted during the planning and preparation steps.

After a successful deployment, Helm returns the following message:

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

Use the following default URL to access HCL DX Compose (WebEngine and WCM):

- **HCL DX Compose (WebEngine and WCM)**

    `https://yourserver/wps/portal`

- **HCL DX Compose (WebEngine Administration Center)**

    `https://yourserver/adminCenter`

- `yourserver`: The host name or IP address of the HCL DX server.

## (Optional) Automated host extraction

As described in the [Configuring networking](../kubernetes_deployment/preparation/mandatory_tasks/prepare_configure_networking.md) topic, you might not know the external IP address or fully qualified domain name (FQDN) of your deployment, and the host value is empty. In that case, run the Helm upgrade command. Helm automatically polls HAProxy and extracts the IP address or FQDN values. The Helm Chart logic then populates all application configurations with the correct settings.

To trigger the automated host extraction, run the following Helm upgrade command as shown in the example:

```
# Helm upgrade command
helm upgrade -n my-namespace -f path/to/your/custom-values.yaml your-release-name path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz
```

- `my-namespace`: The namespace where your HCL DX Compose 9.5 deployment is installed.
- `path/to/your/custom-values.yaml`: The path to the custom-values.yaml file that you created, which contains all deployment configuration.
- `your-release-name`: The Helm release name that you used in the Helm install command.
- `path/to/hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz`: The HCL DX Compose 9.5 Helm chart that you extracted during the planning and preparation steps.

## Installing with the sample values file

For WebEngine-related configurations, use the sample values file provided inside the Helm chart. The file is in the unpacked chart directory under `values-samples/webEngine/webEngine-sample.yaml`. This file disables HCL DX pods, enables the WebEngine container, and provides a starting point for a custom WebEngine configuration.

To install the Helm chart with the sample values file, add the file as an additional argument to the `helm install` command. For example:

```sh
helm install -n <NAMESPACE> <RELEASE-NAME> path/to/the/dx-chart -f <your-existing-custom-values-file> -f webEngine-sample.yaml
```

- `<NAMESPACE>`: The namespace where your HCL DX Compose deployment is installed.
- `<RELEASE-NAME>`: The Helm release name.
- `path/to/the/dx-chart`: The path to the HCL DX Compose Helm chart.
- `<your-existing-custom-values-file>`: The path to your existing custom values file.
- `webEngine-sample.yaml`: The WebEngine sample values file.

## HCLSoftware U learning materials

!!!note
	Access HCLSoftware U resources for free. [Log in](https://hclsoftwareu.hcl-software.com/login-page){target="_blank"} or [Sign up](https://hclsoftwareu.hcl-software.com/hclsoftwareu-signup){target="_blank"} to get started. If you have further questions, [Contact us](https://hclsoftwareu.hcl-software.com/contactus){target="_blank"} or check the [FAQ](https://hclsoftwareu.hcl-software.com/frequently-asked-questions){target="_blank"}.


For an introduction and a demo on DX deployment, go to [Deployment for Beginners](https://hclsoftwareu.hcl-software.com/component/axs/?view=sso_config&id=4&forward=https%3A%2F%2Fhclsoftwareu.hcl-software.com%2Fcourses%2Flesson%2F%3Fid%3D1479){target="_blank"}. Several deployment options are provided in the course.
