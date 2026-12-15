# Installing and Deploying Search V2 Authoring

This section provides detailed instructions for manually installing and deploying the Search V2 Authoring application.

!!! note 
    Search V2 Authoring can be enabled for container-based deployments.

## Packaging, installing, and deploying design

Search V2 Authoring is a search integration portlet configured to load static assets such as JavaScript, stylesheets, and HTML markup. It is located above the existing Authoring portlet on the same Authoring page. You can enable or disable it using Helm for container-based deployments. The enable task deploys and configures the portlet, creates the HTTP outbound proxy policy to allow Digital Experience (DX) Compose to fetch the assets, then deploys the page.

For container-based Helm deployment, you can configure the `values.yaml` file to enable Search V2 Authoring by default.

!!! important
    Before you can enable Search V2 Authoring, you need to install Search V2 Authoring. For more information on how to install this feature, refer to [Installing the Search V2 backend](https://help.hcl-software.com/digital-experience/9.5/latest/deployment/install/container/helm_deployment/preparation/optional_tasks/optional_install_new_search/){target="_blank"}.

## Enabling and disabling Search V2 Authoring

This section describes how to enable and disable Search V2 Authoring manually.

The `enable-search-v2` config task is not automatically executed. You can enable and disable this task by running `enable-search-v2` and `disable-search-v2` respectively. Once enabled, you can also use it after creating a Virtual Portal.

!!! important
    Before manually enabling Search V2 Authoring, you need to enable Practitioner Studio. For more information on how to enable Practitioner Studio, refer to [Enabling Practitioner Studio](https://help.hcl-software.com/digital-experience/9.5/latest/build_sites/practitioner_studio/working_with_ps/enable_prac_studio/){target="_blank"}.

For more information on how to do container-based Helm deployments, refer to [Deploying using Helm](https://help.hcl-software.com/digital-experience/9.5/latest/deployment/install/container/helm_deployment/overview/){target="_blank"}.      

### Enabling Search V2 Authoring through Helm deployment


Apply the following changes to your installation `values.yaml` to enable Search V2 Authoring.

```
# Application configuration
configuration:
  # Application specific configuration for Core
  core:
      # Settings for SearchV2 UI configuration
      search:
        # Determines if search ui v2 is enabled or not
        uiV2Enabled: true
        # Determines which search is used in wcm authoring
        wcmVersion: "v2"
```

### Disabling Search V2 Authoring through Helm deployment


Apply the following changes to your installation `values.yaml` to disable Search V2 Authoring.

```
# Application configuration
configuration:
  # Application specific configuration for Core
  core:
      # Settings for SearchV2 UI configuration
      search:
        # Determines if search ui v2 is enabled or not
        uiV2Enabled: false
        # Determines which search is used in wcm authoring
        wcmVersion: "v1"
```
