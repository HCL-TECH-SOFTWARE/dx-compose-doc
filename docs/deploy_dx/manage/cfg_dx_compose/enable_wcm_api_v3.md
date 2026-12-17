# Enabling and disabling WCM REST API V3

This guide explains how to enable and disable the Web Content Manager (WCM) REST API V3 service in an HCL Digital Experience (DX) Compose deployment.

## Overview

The WCM REST API V3 service provides REST API endpoints for accessing WCM content, libraries, site areas, and related resources. Enabling or disabling this configuration toggles request routing for the API endpoints within the WebEngine runtime without stopping the underlying WebEngine container service.

## Prerequisites

- HCL DX Compose CF238 or a later version is installed in the target environment.
- A Kubernetes cluster is running an active Helm deployment.
- Administrative access is available to edit and apply the Helm values.yaml configuration file.
- The WebEngine container service is running and operational.

## Enabling or disabling WCM API V3

WCM API V3 is enabled by default. To change its state:

1. Update `values.yaml` with the target boolean value:

    ```yaml
    configuration:
      webEngine:
        # WCM API V3 is enabled by default. Set to false to disable it
        # (all /dx/api/wcm/v3 endpoints return 503 until re-enabled).
        wcmApiV3Enabled: false
    ```

2. Apply the changes:

    ```bash
    helm upgrade dx-deployment hcl/hcl-dx-deployment \
      -f values.yaml \
      --namespace dx
    ```

## Next step

Once the WCM API V3 service is enabled, you can start using it. For detailed information on authentication, endpoints, usage examples, and best practices, refer to [Configuring WCM REST API V3](../working_with_compose/wcm_rest_v3/configure_wcm_rest_v3.md).

???+ info "Related information"
    - [Configuring WCM REST API V3](../working_with_compose/wcm_rest_v3/configure_wcm_rest_v3.md)
    - [REST service for Web Content Manager V3](../working_with_compose/wcm_rest_v3/index.md)
    - [Helm deployment configuration](../../install/kubernetes_deployment/preparation/mandatory_tasks/prepare_configuration.md)
    - [Troubleshooting WCM REST API V3](../working_with_compose/wcm_rest_v3/troubleshooting.md).
