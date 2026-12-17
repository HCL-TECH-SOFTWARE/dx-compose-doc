# Quickstart: WCM REST API V3

The following sample workflow uses the fictional Nex Haven site to demonstrate how IDs flow between Web Content Manager (WCM) REST API V3 calls. The workflow is neither required nor exhaustive, so adapt the steps and sample data to your environment. Optional examples show other resources that you can use.

## Prerequisites

- Confirm that WCM REST API V3 is enabled and that you can authenticate. For more information, refer to [Configuring WCM REST API V3](configure_wcm_rest_v3.md).
- Confirm that a library with at least one authoring template exists.

## Example: Nex Haven website content

To run the create requests more than once, use unique names.

### Find a library

List libraries and choose one to hold the Nex Haven content. Copy its ID and use it for the `libraryId` value in later requests.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/libraries?limit=10"
```

- `your-dx-host`: The HCL Digital Experience (DX) Compose host name.
- `user:password`: The username and password of a DX Compose user.

### Create a site area

Create a site area in the selected library. Copy its returned ID for the content request.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven",
    "title": "Nex Haven",
    "description": "Website content for Nex Haven",
    "libraryId": "<LIBRARY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/site-areas
```

`<LIBRARY_ID>`: The ID of the library that you choose.

### Create a taxonomy

Create a taxonomy in the same library.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-content",
    "title": "Nex Haven Content Categories",
    "description": "Categories for Nex Haven website content",
    "libraryId": "<LIBRARY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies
```

### Create a category

Create a category under the taxonomy. Set `parentId` to the taxonomy ID returned in the previous step.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "featured-stories",
    "title": "Featured Stories",
    "description": "Featured content for Nex Haven",
    "parentId": "<TAXONOMY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

`<TAXONOMY_ID>`: (Required) The ID of the new taxonomy.

### Find an authoring template

List the content templates in the library and choose an authoring template. Use its ID as `<CONTENT_TEMPLATE_ID>`. The `new-content` endpoint shows the values and element structure expected by that template.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates?libraryId=<LIBRARY_ID>&limit=10"

curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates/<CONTENT_TEMPLATE_ID>/new-content"
```

`<CONTENT_TEMPLATE_ID>`: The ID of the authoring template that you choose from the list.

### Create an article

Create content using the site area, authoring template, and category IDs from the earlier requests. If the selected authoring template has required elements, include their values in `elements` according to the `new-content` response.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-welcome-article",
    "title": "Welcome to Nex Haven",
    "description": "Introducing Nex Haven and its services",
    "libraryId": "<LIBRARY_ID>",
    "siteAreaId": "<SITE_AREA_ID>",
    "templateId": "<CONTENT_TEMPLATE_ID>",
    "categories": ["<CATEGORY_ID>"]
  }' \
  https://your-dx-host/dx/api/wcm/v3/contents
```

- `<SITE_AREA_ID>`: The ID of the new site area.
- `<CATEGORY_ID>`: The ID of the new category.

Copy the returned content ID for the search and reference requests.

### Search for the article

Search for the article by keyword.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/search?q=nex-haven-welcome&limit=10"
```

### Check item references

List items that reference the new content. The result can be empty until another item references it.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/references?uuid=<CONTENT_ID>&direction=inbound"
```

`<CONTENT_ID>`: The ID of the new article.

### Check page references

List portal pages that use the article. The result can be empty if the article is not used by a portal page.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents/<CONTENT_ID>/page-references?offset=0&limit=10"
```

For more information, refer to [Libraries](use_wcm_rest_v3/libraries.md), [Taxonomies](use_wcm_rest_v3/taxonomies.md), [Categories](use_wcm_rest_v3/categories.md), [Content templates](use_wcm_rest_v3/content_templates.md), [Content](use_wcm_rest_v3/content.md), [Search](use_wcm_rest_v3/search.md), and [Page references and item references](use_wcm_rest_v3/references.md).

## Optional examples

### Presentation template

A presentation template holds the markup that renders content. Creating one does not automatically assign it to the content item.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-article-template",
    "libraryId": "<LIBRARY_ID>",
    "title": "Nex Haven Article Template",
    "description": "Presentation template for Nex Haven articles",
    "content": {
      "type": "text/html",
      "value": "<article>[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates
```

For more information, refer to [Presentation templates](use_wcm_rest_v3/presentation_templates.md).

### Components

Components are reusable building blocks that content can reference. This example lists short text components in the selected library.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/components?libraryId=<LIBRARY_ID>&type=ShortText&limit=10"
```

For more information, refer to [Components](use_wcm_rest_v3/components.md).

### Project template

A project template provides default settings for new projects. List available templates and use an ID from the response if you want to create a project from a template.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/project-templates?limit=10"
```

For more information, refer to [Project templates](use_wcm_rest_v3/project_templates.md).

### Project

A project can group Nex Haven content for review and publishing. This example creates the project. Replace the approver DN with a user or group that exists in your environment. Attaching items and progressing a project through review depends on the item's workflow configuration.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-site-content",
    "title": "Nex Haven Website Content",
    "projectSettings": {
      "approvers": [ { "distinguishedName": "<DN of an existing user or group>" } ],
      "approvalRequiredFrom": "ANY_APPROVER",
      "publishOption": "MANUAL"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/projects
```

For more information, refer to [Projects](use_wcm_rest_v3/projects.md) and [Project templates](use_wcm_rest_v3/project_templates.md).

???+ info "Related information"
    - [Using Web Content Manager REST API V3](use_wcm_rest_v3/index.md)
    - [Managing taxonomies](use_wcm_rest_v3/taxonomies.md)
    - [Managing categories](use_wcm_rest_v3/categories.md)
    - [Managing presentation templates](use_wcm_rest_v3/presentation_templates.md)
    - [Managing components](use_wcm_rest_v3/components.md)
    - [Managing content templates](use_wcm_rest_v3/content_templates.md)
    - [Managing project templates](use_wcm_rest_v3/project_templates.md)
    - [Managing projects](use_wcm_rest_v3/projects.md)
    - [Managing references](use_wcm_rest_v3/references.md)
    - [Configuring WCM REST API V3](configure_wcm_rest_v3.md)
