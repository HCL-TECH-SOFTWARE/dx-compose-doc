# Quickstart: WCM REST API v3

This page provides a sample workflow for quickstart and onboarding. It uses the fictional Nex Haven site to demonstrate how IDs can flow between a few WCM REST API v3 calls. This is not a required or exhaustive workflow; adapt the steps and sample data to your environment. Optional examples show other resources you may use.

!!!note
    Before you begin, make sure that the API is enabled and that you can authenticate, as described in [Configuring WCM REST API v3](configure_wcm_rest_v3.md). Replace `your-dx-host` and `user:password` with your host and credentials. Replace each `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholder with the ID returned by the earlier request or with an ID from your environment. The workflow requires an existing library and an authoring template in that library. Use unique names if you run the create requests more than once. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Example: Nex Haven website content

### 1. Find a library

List libraries and choose one to hold the Nex Haven content. Copy its ID and use it for the `libraryId` value in later requests.

**Why:** WCM items belong to a library, so later create requests need the library ID.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/libraries?limit=10"
```

### 2. Create a site area

Create a site area in the selected library. Copy its returned ID for the content request.

**Why:** A site area organizes the library's content and provides the location for the article.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven",
    "title": "Nex Haven",
    "description": "Website content for Nex Haven",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/site-areas
```

### 3. Create a taxonomy

Create a taxonomy in the same library.

**Why:** The taxonomy is the top level of a classification hierarchy. It groups related categories so content can be classified consistently.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-content",
    "title": "Nex Haven Content Categories",
    "description": "Categories for Nex Haven website content",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies
```

### 4. Create a category

Create a category under the taxonomy. Set `parentId` to the taxonomy ID returned in the previous step.

**Why:** The category provides a specific label for classifying content. The article request uses its ID to associate the article with this category.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "featured-stories",
    "title": "Featured Stories",
    "description": "Featured content for Nex Haven",
    "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

### 5. Find an authoring template

List the content templates in the library and choose an authoring template. Use its ID as `TEMPLATE_ID`. The `new-content` endpoint shows the values and element structure expected by that template.

**Why:** The authoring template defines the structure and elements available when creating content.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"

curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/new-content"
```

### 6. Create an article

Create content using the site area, authoring template, and category IDs returned above. If the selected authoring template has required elements, include their values in `elements` according to the `new-content` response.

**Why:** This creates the example article in the chosen library and site area, using the template's structure and the category for classification.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-welcome-article",
    "title": "Welcome to Nex Haven",
    "description": "Introducing Nex Haven and its services",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "siteAreaId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "templateId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "categories": ["xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"]
  }' \
  https://your-dx-host/dx/api/wcm/v3/contents
```

Copy the returned content ID for the search and reference requests.

### 7. Search for the article

Search for the article by keyword.

**Why:** Searching confirms the new article can be found through the API.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/search?q=nex-haven-welcome&limit=10"
```

### 8. Check item references

List items that reference the new content. The result can be empty until another item references it.

**Why:** This demonstrates how to inspect relationships to the article; an empty result is expected when nothing references it yet.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/references?uuid=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&direction=inbound"
```

### 9. Check page references

List portal pages that use the article. The result can be empty if the article is not used by a portal page.

**Why:** Item references and page references answer different questions; this request checks whether portal pages use the content.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/page-references?offset=0&limit=10"
```

For details, refer to [Libraries and core WCM resources](use_wcm_rest_v3/index.md#libraries), [Taxonomies](use_wcm_rest_v3/taxonomies.md), [Categories](use_wcm_rest_v3/categories.md), [Content templates](use_wcm_rest_v3/content_templates.md), [Content](use_wcm_rest_v3/index.md#content), [Search](use_wcm_rest_v3/index.md#search), and [Page references and item references](use_wcm_rest_v3/references.md).

## One example from each additional domain

The main workflow covers the core authoring path. These examples introduce other implemented domains; they are optional and are not required to complete that workflow.

### Presentation template

A presentation template holds the markup that renders content. Creating one does not automatically assign it to the content item.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "nex-haven-article-template",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "title": "Nex Haven Article Template",
    "description": "Presentation template for Nex Haven articles",
    "content": {
      "type": "text/html",
      "value": "<article>[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates
```

For details, refer to [Presentation templates](use_wcm_rest_v3/presentation_templates.md).

### Components

Components are reusable building blocks that content can reference. This example lists short text components in the selected library.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/components?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&type=ShortText&limit=10"
```

For details, refer to [Components](use_wcm_rest_v3/components.md).

### Project template

A project template provides default settings for new projects. List available templates and use an ID from the response if you want to create a project from a template.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/project-templates?limit=10"
```

For details, refer to [Project templates](use_wcm_rest_v3/project_templates.md).

### Project

A project can group Nex Haven content for review and publishing. This example creates the project; replace the approver DN with a user or group that exists in your environment. Attaching items and progressing a project through review depends on the item's workflow configuration.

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

For details, refer to [Projects](use_wcm_rest_v3/projects.md) and [Project templates](use_wcm_rest_v3/project_templates.md).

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
