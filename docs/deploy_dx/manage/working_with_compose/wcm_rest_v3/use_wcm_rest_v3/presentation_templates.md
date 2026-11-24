# Managing presentation templates with WCM REST API v3

This guide shows how to create, retrieve, list, update, and delete presentation templates with the Web Content Manager (WCM) REST API v3. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /presentation-templates`; `GET`, `PUT`, `PATCH`, and `DELETE /presentation-templates/{id}`

`PUT` and `PATCH` require the `ETag` value from a previous `GET` in an `If-Match` header. A request without `If-Match` returns `428`, and a stale value returns `412`. For details, refer to [412 Precondition Failed (ETAG mismatch)](index.md#412-precondition-failed-etag-mismatch).

A presentation template holds the markup that renders content. It belongs to a library, so `libraryId` is required when you create one. The markup goes in `content`, with a MIME `type` and a `value`.

## Creating a presentation template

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

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "article-template",
  "type": "PresentationTemplate",
  "title": { "lang": "en", "value": "Article Template" },
  "description": { "lang": "en", "value": "Default template for articles" },
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content",
  "status": "PUBLISHED",
  "content": {
    "type": "text/html",
    "value": "<article>[Element context=\"current\" type=\"content\" key=\"Body\"]</article>"
  },
  "processConnectTags": false
}
```

You can also add a `workflow` object, for example with `workflowId`, `publishDate`, or `expiryDate`. Replace the workflow ID with a workflow from your environment.

## Listing and retrieving presentation templates

```bash
# List the presentation templates in a library
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/presentation-templates?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"

# Retrieve one presentation template
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The list supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `status`, `includeMetadata`, and `fields`. A `GET` by ID returns the summary and an `ETag` header. The summary does not include `content`:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "article-template",
  "type": "PresentationTemplate",
  "status": "PUBLISHED",
  "title": { "lang": "en", "value": "Article Template" },
  "description": { "lang": "en", "value": "Default template for articles" },
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content"
}
```

## Updating and deleting a presentation template

`PATCH` changes only the properties that you send:

```bash
curl -k -u user:password \
  -X PATCH \
  -H "Content-Type: application/json" \
  -H 'If-Match: "xxxxxxxxxxxxxxxx"' \
  -d '{ "title": "Updated Article Template" }' \
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

`PUT` replaces the template. Use the `ETag` header from the previous response:

```bash
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "xxxxxxxxxxxxxxxx"' \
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
  https://your-dx-host/dx/api/wcm/v3/presentation-templates/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Both requests return `200` with the updated template and a new `ETag` header. To delete a template, send `DELETE /presentation-templates/{id}`. The response is `204`, and a later `GET` returns `404`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
