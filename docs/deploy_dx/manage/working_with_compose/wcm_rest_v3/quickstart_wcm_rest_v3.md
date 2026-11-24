# Quickstart: WCM REST API v3

This quickstart shows one simple call for each resource area of the Web Content Manager (WCM) REST API v3. Each section links to the detailed topic for that area.

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment, and replace `your-dx-host` and `user:password` with your host and credentials. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer. Before you begin, make sure that the API is enabled and that you can authenticate, as described in [Configuring WCM REST API v3](configure_wcm_rest_v3.md).

## Libraries

Libraries contain WCM items. List them to find the library ID that other calls need.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/libraries?limit=10"
```

For more, refer to [Libraries](use_wcm_rest_v3/index.md#libraries).

## Content

Content items hold the web content. List the content in a library.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"
```

For more, refer to [Content](use_wcm_rest_v3/index.md#content).

## Site areas

Site areas organize content in a library. List the site areas in a library.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/site-areas?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

For more, refer to [Site areas](use_wcm_rest_v3/index.md#site-areas).

## Search

Search finds items across resources.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/search?q=welcome&limit=10"
```

For more, refer to [Search](use_wcm_rest_v3/index.md#search).

## Taxonomies

A taxonomy is the top level of a category hierarchy. Create a taxonomy in a library.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "product-categories",
    "title": "Product Categories",
    "description": "Product classification taxonomy",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies
```

For more, refer to [Taxonomies](use_wcm_rest_v3/taxonomies.md).

## Categories

Categories classify content under a taxonomy or another category. Create a category under a taxonomy.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "electronics",
    "title": "Electronics",
    "description": "Electronic products category",
    "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

For more, refer to [Categories](use_wcm_rest_v3/categories.md).

## Presentation templates

Presentation templates hold the markup that renders content. Create a presentation template in a library.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "article-template",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "title": "Article Template",
    "description": "Default template for articles",
    "content": {
      "type": "text/html",
      "value": "<article>[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
    },
    "processConnectTags": false
  }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates
```

For more, refer to [Presentation templates](use_wcm_rest_v3/presentation_templates.md).

## Components

Components are reusable building blocks that content can reference. List the short text components in a library.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/components?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&type=ShortText&limit=10"
```

For more, refer to [Components](use_wcm_rest_v3/components.md).

## Content templates

Content templates define how new content is created. Get the new-content form values for a template.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/new-content"
```

For more, refer to [Content templates](use_wcm_rest_v3/content_templates.md).

## Project templates and projects

Projects group draft items so they can go through review and be published together. A project template provides the default settings for new projects. Create a project.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "spring-campaign",
    "title": "Spring campaign",
    "projectSettings": {
      "approvers": [ { "distinguishedName": "uid=approver,o=defaultWIMFileBasedRealm" } ],
      "approvalRequiredFrom": "ANY_APPROVER",
      "publishOption": "MANUAL"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/projects
```

For more, refer to [Projects](use_wcm_rest_v3/projects.md) and [Project templates](use_wcm_rest_v3/project_templates.md).

## Page references and item references

Page references list the portal pages that use a content item. References list the items that reference a WCM item, or that it references. List the inbound references of an item.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/references?uuid=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&direction=inbound"
```

For more, refer to [Page references and item references](use_wcm_rest_v3/references.md).

???+ info "Related information"
    - [Using Web Content Manager REST API v3](use_wcm_rest_v3/index.md)
    - [Managing taxonomies with WCM REST API v3](use_wcm_rest_v3/taxonomies.md)
    - [Managing categories with WCM REST API v3](use_wcm_rest_v3/categories.md)
    - [Managing presentation templates with WCM REST API v3](use_wcm_rest_v3/presentation_templates.md)
    - [Managing components with WCM REST API v3](use_wcm_rest_v3/components.md)
    - [Managing content templates with WCM REST API v3](use_wcm_rest_v3/content_templates.md)
    - [Managing project templates with WCM REST API v3](use_wcm_rest_v3/project_templates.md)
    - [Managing projects with WCM REST API v3](use_wcm_rest_v3/projects.md)
    - [Managing page references and item references with WCM REST API v3](use_wcm_rest_v3/references.md)
    - [Configuring WCM REST API v3](configure_wcm_rest_v3.md)
