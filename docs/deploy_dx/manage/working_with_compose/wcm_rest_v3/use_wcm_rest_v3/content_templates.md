# Managing content templates with WCM REST API v3

This guide describes how to use the Web Content Manager (WCM) REST API v3 content templates endpoints, which are new in CF240. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /content-templates`; `GET`, `PUT`, `PATCH`, and `DELETE /content-templates/{id}`; `POST /content-templates/{id}/apply`; `GET /content-templates/{id}/new-content`

Content templates (authoring templates) define the elements of the content that is created from them.

- List, create, retrieve, replace, patch, and delete templates with `/content-templates` and `/content-templates/{id}`.
- `GET /content-templates/{id}/new-content` returns a content skeleton based on the template. The skeleton has placeholder IDs and `"status": "Draft"`. Complete it and send it to `POST /contents` to create the content.
- `POST /content-templates/{id}/apply` applies the current template definition to content that was created from it. The request options mirror the **Update items** choices in the authoring UI, for example `addNewElements`, `removeExistingElements`, `replaceChangedElements`, `saveItemsAsDraft`, and `saveInvalidItems`. The response reports item-level counters, such as the number of items updated, failed validation, or skipped. Refer to the `apply` request and response schemas in the API Explorer for every option and its default.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/new-content"
```

## Listing content templates

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"
```

The list supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`.

## Creating a content template

The request requires `name` and `libraryId`:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "article-template",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/content-templates
```

Response (201 created, abbreviated). When you omit `title`, the title is the same as the name:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "article-template",
  "title": { "lang": "en", "value": "article-template" },
  "type": "ContentTemplate",
  "status": "PUBLISHED",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

Use a unique name. The request body also accepts `title`, `description`, `folderId`, `workflow`, and a `content` object with the default elements and content properties, as shown in the examples in the OpenAPI specification.

## Applying a content template

To apply the current template definition to the content that was created from it, send the IDs of the content items. For example, to add new elements and to fill mandatory values from a content item that you choose as the donor:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "contentIds": ["xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"],
    "enterValuesForMandatoryFields": true,
    "templateContentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "addNewElements": true
  }' \
  https://your-dx-host/dx/api/wcm/v3/content-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/apply
```

The response reports item-level counters, for example:

```json
{
  "contentTemplateId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "contentTemplateName": "article-template",
  "totalCount": 1,
  "convertedCount": 1,
  "alreadyHasDraftsCount": 0,
  "invalidCount": 0,
  "skippedCount": 0
}
```

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
