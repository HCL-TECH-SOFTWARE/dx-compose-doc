# Managing presentation templates

A presentation template holds the markup that renders content. This guide shows how to create, retrieve, list, update, and delete presentation templates with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/presentation-templates` | Lists presentation templates. |
| `POST` | `/presentation-templates` | Creates a presentation template in a library. |
| `GET` | `/presentation-templates/{id}` | Returns a presentation template by ID. |
| `PUT` | `/presentation-templates/{id}` | Replaces a presentation template. |
| `PATCH` | `/presentation-templates/{id}` | Updates presentation template properties you specify. |
| `DELETE` | `/presentation-templates/{id}` | Removes a presentation template. |

## Listing presentation templates

To retrieve a list of the presentation templates in a library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/presentation-templates?libraryId=<LIBRARY_ID>&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `status`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Retrieving a specific presentation template

To retrieve details of a specific presentation template by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/<PRESENTATION_TEMPLATE_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<PRESENTATION_TEMPLATE_ID>`: The ID of the presentation template.

The API returns the presentation template summary and an `ETag` header. The summary does not include `content`:

```json
{
  "id": "<PRESENTATION_TEMPLATE_ID>",
  "name": "article-template",
  "type": "PresentationTemplate",
  "status": "PUBLISHED",
  "title": { "lang": "en", "value": "Article Template" },
  "description": { "lang": "en", "value": "Default template for articles" },
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content"
}
```

`<LIBRARY_ID>`: The ID of the library that contains the presentation template.

## Creating a presentation template

To create a presentation template in a library:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "article-template",
    "libraryId": "<LIBRARY_ID>",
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

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: (Required) The ID of the library that the presentation template belongs to.
- `content`: The markup of the presentation template, with a MIME `type` and a `value`.

!!!note
    To set workflow settings for the presentation template, add a `workflow` object with `workflowId`, `publishDate`, or `expiryDate`. Use the ID of a workflow from your environment as `workflowId`.

The API returns `201 Created` and the new presentation template:

```json
{
  "id": "<PRESENTATION_TEMPLATE_ID>",
  "name": "article-template",
  "type": "PresentationTemplate",
  "title": { "lang": "en", "value": "Article Template" },
  "description": { "lang": "en", "value": "Default template for articles" },
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content",
  "status": "PUBLISHED",
  "content": {
    "type": "text/html",
    "value": "<article>[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
  },
  "processConnectTags": false
}
```

`<PRESENTATION_TEMPLATE_ID>`: The ID of the new presentation template.

## Updating a presentation template

To update specific properties of a presentation template using `PATCH`:

```bash
curl -k -u user:password \
  -X PATCH \
  -H "Content-Type: application/json" \
  -H 'If-Match: "<ETAG>"' \
  -d '{ "title": "Updated Article Template" }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/<PRESENTATION_TEMPLATE_ID>
```

To replace a presentation template using `PUT`:

```bash
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "<ETAG>"' \
  -d '{
    "name": "article-template",
    "title": "Updated Article Template",
    "description": "Updated template for articles",
    "content": {
      "type": "text/html",
      "value": "<article class=\"article\">[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
    },
    "processConnectTags": false
  }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/<PRESENTATION_TEMPLATE_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<ETAG>`: The `ETag` value from a previous `GET` of the presentation template.
- `<PRESENTATION_TEMPLATE_ID>`: The ID of the presentation template.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

For both requests, the API returns `200 OK`, the updated presentation template, and a new `ETag` header.

## Deleting a presentation template

To delete a presentation template:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/<PRESENTATION_TEMPLATE_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<PRESENTATION_TEMPLATE_ID>`: The ID of the presentation template.

The API returns `204 No Content`. A `GET` request for the deleted presentation template then returns `404 Not Found`.

???+ info "Related information"
    - [Managing components](components.md)
    - [Managing WCM content](content.md)
