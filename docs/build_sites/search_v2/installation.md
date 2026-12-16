# Installing and deploying Search V2

This section contains instructions on how to install and deploy the Search V2 application manually.

!!! note
    You can enable SearchV2 for container-based deployments.

## Packaging, installing, and deploying design

Search V2 is an instance of a search integration portlet configured to point to where the static assets such as Javascript, stylesheets, and HTML markup can be loaded from. You can enable or disable it using Helm for container-based deployments. The enable task would deploy, configure the portlet, create the http outbound proxy policy so Digital Experience (DX) Compose can fetch the assets, and then deploy the page.

For container-based Helm deployment, you can configure the deployment `values.yaml` file to enable Search V2 by default.

!!! important
    - Before you can enable Search V2, you need to install Search V2. For more information on how to install this feature, refer to [Installing Search V2](https://help.hcl-software.com/digital-experience/9.5/latest/deployment/install/container/helm_deployment/preparation/optional_tasks/optional_install_new_search/){target="_blank"}.
    - Before manually enabling Search V2, you need to enable Practitioner Studio. For more information on how to enable Practitioner Studio, refer to [Enabling Practitioner Studio](https://help.hcl-software.com/digital-experience/9.5/latest/build_sites/practitioner_studio/working_with_ps/enable_prac_studio/){target="_blank"}.
    - For more information on how to do container-based Helm deployments, refer to [Deploying using Helm](https://help.hcl-software.com/digital-experience/9.5/latest/deployment/install/container/helm_deployment/overview/){target="_blank"}.

### Enabling Search V2

=== "Using Helm"

    Apply the following changes to your installation `values.yaml` file.

    ```
    # Application configuration
    configuration:
    # Application specific configuration for Core
    core:
        # Settings for SearchV2 UI configuration
        search:
            # Determines if search ui v2 is enabled or not
            uiV2Enabled: true
            # Determines to which search center any input box on DX redirects by default
            inputRedirectVersion: "v2"
    ```

### Disabling Search V2

=== "Using Helm"

    Apply the following changes to your installation `values.yaml` to disable Search V2.

    ```
    # Application configuration
    configuration:
    # Application specific configuration for Core
    core:
        # Settings for SearchV2 UI configuration
        search:
            # Determines if search ui v2 is enabled or not
            uiV2Enabled: false
            # Determines to which search center any input box on DX redirects by default
            inputRedirectVersion: "v1"
    ```

