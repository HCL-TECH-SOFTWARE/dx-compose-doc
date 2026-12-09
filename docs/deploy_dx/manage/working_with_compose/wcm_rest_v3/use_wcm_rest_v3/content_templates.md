# Managing content templates

Content templates (authoring templates) define the elements of content items. This guide shows how to list and create content templates, get the structure of new content, and apply a content template with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/content-templates` | Lists content templates. |
| `POST` | `/content-templates` | Creates a content template in a library. |
| `GET` | `/content-templates/{id}` | Returns a content template by ID. |
| `PUT` | `/content-templates/{id}` | Replaces a content template. |
| `PATCH` | `/content-templates/{id}` | Updates content template properties you specify. |
| `DELETE` | `/content-templates/{id}` | Removes a content template. |
| `POST` | `/content-templates/{id}/apply` | Applies the current template definition to the content created from it. |
| `GET` | `/content-templates/{id}/new-content` | Returns the structure of a new content item based on the template. |

`PUT` and `PATCH` require the `ETag` value from a previous `GET` of the content template in an `If-Match` header.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

## Listing content templates

To retrieve a list of the content templates in a library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates?libraryId=<LIBRARY_ID>&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Creating a content template

To create a content template:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "article-template",
    "libraryId": "<LIBRARY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/content-templates
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: (Required) The ID of the library that the content template belongs to.
- `name`: (Required) A unique name for the content template.

!!!note
    To set more properties, add `title`, `description`, `folderId`, `workflow`, or a `content` object with the default elements and content properties to the request body. For examples, refer to the OpenAPI specification.

The API returns `201 Created` and the new content template, and the `title` defaults to the `name`:

```json
{
  "id": "<CONTENT_TEMPLATE_ID>",
  "name": "article-template",
  "title": { "lang": "en", "value": "article-template" },
  "type": "ContentTemplate",
  "status": "PUBLISHED",
  "libraryId": "<LIBRARY_ID>"
}
```

`<CONTENT_TEMPLATE_ID>`: The ID of the new content template.

## Retrieving the structure of new content

To retrieve the structure of a new content item based on a content template:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/content-templates/<CONTENT_TEMPLATE_ID>/new-content"
```

- `your-dx-host`: The DX Compose host name.
- `<CONTENT_TEMPLATE_ID>`: The ID of the content template.

The API returns the structure of a new content item, with placeholder IDs and `"status": "Draft"`. To create the content, complete the structure and send it to `POST /contents`. For more information, refer to [Creating content](content.md#creating-content).

## Applying a content template

To apply the current template definition to the content items that use the content template:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "contentIds": ["<CONTENT_ID>"],
    "enterValuesForMandatoryFields": true,
    "templateContentId": "<DONOR_CONTENT_ID>",
    "addNewElements": true
  }' \
  https://your-dx-host/dx/api/wcm/v3/content-templates/<CONTENT_TEMPLATE_ID>/apply
```

- `your-dx-host`: The DX Compose host name.
- `<CONTENT_TEMPLATE_ID>`: The ID of the content template.
- `<CONTENT_ID>`: The ID of a content item that uses the content template.
- `<DONOR_CONTENT_ID>`: The ID of the content item that supplies the values for mandatory fields.

The request options mirror the **Update items** choices in the authoring UI:

| Option | Description |
| ------ | ----------- |
| `addNewElements` | Adds new elements to the content. |
| `removeElements` | Removes elements from the content. |
| `replaceChangedElements` | — |
| `saveItemsAsDrafts` | Saves the items as drafts. |
| `saveInvalidItems` | Saves invalid items. |
| `enterValuesForMandatoryFields` | Fills mandatory values from the donor content item. |

For the complete list of options and their default values, refer to the `apply` request and response schemas in the API Explorer.

The API returns the number of content items that the operation updated, skipped, or found invalid:

```json
{
  "contentTemplateId": "<CONTENT_TEMPLATE_ID>",
  "contentTemplateName": "article-template",
  "totalCount": 1,
  "convertedCount": 1,
  "alreadyHasDraftsCount": 0,
  "invalidCount": 0,
  "skippedCount": 0
}
```

???+ info "Related information"
    [Managing WCM content](content.md)
