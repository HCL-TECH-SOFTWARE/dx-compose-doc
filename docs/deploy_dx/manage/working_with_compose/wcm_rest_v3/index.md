# REST service for Web Content Manager v3

The HCL Digital Experience (DX) Web Content Manager (WCM) API v3 provides REST access to WCM content, libraries, site areas, categories, taxonomies, presentation templates, components, content templates, project templates, projects, and references. Built on Java API for RESTful Web Services (JAX-RS) 2.1 and Java Platform, Enterprise Edition (Java EE) 8 standards, it offers simplified JSON payloads and standard HTTP operations.

<div style="position: relative; padding-bottom: calc(56.885% + 41px); height: 0px; width: 100%;"><iframe src="https://demo.arcade.software/j90iWMzIAniKgYgMXAyY?embed&embed_mobile=tab&embed_desktop=inline&show_copy_link=true" title="Discover HCL DX WCM V3 APIs" frameborder="0" loading="lazy" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="clipboard-write; autoplay" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; color-scheme: light;" ></iframe></div>

## Features

- Deploy REST APIs compliant with JAX-RS 2.1 and Java EE 8.
- Generate API documentation automatically using OpenAPI 3.0 specifications.
- Process simplified JSON payloads without nested Atom format complexity.
- Optimize HTTP operations using ETags, JSON Merge Patch (RFC 7396), and sparse fieldsets.
- Test endpoints interactively using the API Explorer.

## Comparing WCM REST API versions

The following table compares WCM REST API v3 with the earlier [WCM REST v2](../../../../manage_content/wcm_development/wcm_rest_v2.md) and [WCM REST v1](https://help.hcl-software.com/digital-experience/9.5/latest/manage_content/wcm_development/wcm_rest/){target="_blank"} APIs.

| Capability | WCM REST v1 | WCM REST v2 | WCM REST v3 |
|---|---|---|---|
| Payload format | XML (Atom), or JSON | JSON only | Simplified JSON without nested Atom format complexity |
| API description | Help center documentation only, no OpenAPI specification: [v1 CRUD overview](https://help.hcl-software.com/digital-experience/8.5/wcm/wcm_rest_crud_overview.html){target="_blank"} | OpenAPI specification and an API explorer | OpenAPI 3.0 specification at `/dx/api/wcm/v3/specs/openapi.json` and an interactive API Explorer with request and response examples |
| Base path | `/wps/mycontenthandler/wcmrest` | `/wps/mycontenthandler/wcmrest-v2` | `/dx/api/wcm/v3` |
| Standards | Atom Publication Protocol | OpenAPI | JAX-RS 2.1, Java EE 8, and OpenAPI 3.0 |
| Safe concurrent updates | ❌ | ❌ | ETags with `If-Match`, so an update to a changed resource is rejected with `412 Precondition Failed` |
| Partial updates | ❌ (`PUT` only) | ❌ (`PUT` only) | JSON Merge Patch (RFC 7396) on supported resources |
| Paging | `page` and `pagesize` parameters, with a total count | `offset` and `limit` (also `page` and `pageSize` in some endpoints), with a total count and a `next` link | `offset` and `limit`, or `page` and `pageSize`, with a `pagination` object and `self`, `first`, and `last` links |
| Field selection | ❌ | ❌ | Sparse fieldsets with `fields` |
| Error responses | XML `errors` with a message code | JSON `errors` with a message code | Structured JSON with `type`, `title`, `status`, `detail`, and `instance` |

## Prerequisites

- HCL DX Compose Cumulative Fix (CF) 238 or a later version is installed in the target environment.
- A Kubernetes cluster is running an active Helm deployment.
- Administrative access is available to edit and apply the Helm values.yaml configuration file.
- The WebEngine container service is running and operational.

## Documentation

- **[Quickstart: WCM REST API v3](quickstart_wcm_rest_v3.md)**  
Try one simple call for each WCM REST API v3 resource area, with links to the detailed topics.
- **[Enabling and disabling Web Content Manager REST API v3](../../cfg_dx_compose/enable_wcm_api_v3.md)**  
Learn how to enable and disable the WCM REST API v3.
- **[Configuring Web Content Manager REST API v3](configure_wcm_rest_v3.md)**  
Learn how to enable, configure, and start using the WCM REST v3 APIs, including authentication methods and basic usage examples.
- **[Using Web Content Manager REST API v3](use_wcm_rest_v3/index.md)**  
Learn how to interact with WCM resources, execute queries, and apply best practices when using WCM REST API v3 endpoints.
- **[Managing taxonomies with WCM REST API v3](use_wcm_rest_v3/taxonomies.md)**  
Learn how to create, retrieve, list, update, and delete taxonomies.
- **[Managing categories with WCM REST API v3](use_wcm_rest_v3/categories.md)**  
Learn how to create, retrieve, list, update, and delete categories.
- **[Managing presentation templates with WCM REST API v3](use_wcm_rest_v3/presentation_templates.md)**  
Learn how to create, retrieve, list, update, and delete presentation templates.
- **[Managing components with WCM REST API v3](use_wcm_rest_v3/components.md)**  
Learn how to list, create, retrieve, update, and delete components.
- **[Managing content templates with WCM REST API v3](use_wcm_rest_v3/content_templates.md)**  
Learn how to use the content templates endpoints, including new-content and apply.
- **[Managing project templates with WCM REST API v3](use_wcm_rest_v3/project_templates.md)**  
Learn how to use the project templates endpoints.
- **[Managing projects with WCM REST API v3](use_wcm_rest_v3/projects.md)**  
Learn how to create projects, add and remove project items, and run project workflow actions.
- **[Managing page references and item references with WCM REST API v3](use_wcm_rest_v3/references.md)**  
Learn how to use the page references and item references endpoints.

## HCLSoftware U learning materials

!!!note
    Access HCLSoftware U resources for free. [Log in](https://hclsoftwareu.hcl-software.com/login-page){target="_blank"} or [Sign up](https://hclsoftwareu.hcl-software.com/hclsoftwareu-signup){target="_blank"} to get started. If you have further questions, [Contact us](https://hclsoftwareu.hcl-software.com/contactus){target="_blank"} or check the [FAQ](https://hclsoftwareu.hcl-software.com/frequently-asked-questions){target="_blank"}.

For an introduction to the WCM V3 API, go to the [What’s New in DX CF238 interactive lesson](https://hclsoftwareu.hcl-software.com/component/axs/?view=sso_config&id=4&forward=https%3A%2F%2Fhclsoftwareu.hcl-software.com%2Fcourses%2Flesson%2F%3Fid%3D4727){target="_blank"}.

???+ info "Related information"
    - [REST service for Web Content Manager v2](../../../../manage_content/wcm_development/wcm_rest_v2.md)
    - [REST service for Web Content Manager v1](https://help.hcl-software.com/digital-experience/9.5/latest/manage_content/wcm_development/wcm_rest/){target="_blank"}
    - [HCL Experience API](https://help.hcl-software.com/digital-experience/9.5/latest/extend_dx/apis/hcl_experience_api/){target="_blank"}
