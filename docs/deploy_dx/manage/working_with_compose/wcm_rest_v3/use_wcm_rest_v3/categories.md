# Managing categories with WCM REST API v3

This guide shows how to create, retrieve, list, update, and delete categories with the Web Content Manager (WCM) REST API v3. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /categories`; `GET`, `PUT`, `PATCH`, and `DELETE /categories/{id}`

`PUT` and `PATCH` require the `ETag` value from a previous `GET` in an `If-Match` header. A request without `If-Match` returns `428`, and a stale value returns `412`. For details, refer to [412 Precondition Failed (ETAG mismatch)](index.md#412-precondition-failed-etag-mismatch).

A category is created under a taxonomy or under another category. Set `parentId` to the ID of the parent (a taxonomy or a category). `parentId` is required; a request without it returns `400` with a violation on the `parentId` field.

## Creating a category under a taxonomy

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

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "type": "Category",
  "name": "electronics",
  "title": { "lang": "en", "value": "Electronics" },
  "description": { "lang": "en", "value": "Electronic products category" },
  "status": "PUBLISHED",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content",
  "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "parentType": "TAXONOMY"
}
```

## Creating a nested category

To nest a category, set `parentId` to the ID of an existing category. You can also set `lang`.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "smartphones",
    "title": "Smartphones",
    "description": "Mobile phones and accessories",
    "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

The response has `"parentType": "CATEGORY"`.

## Listing and retrieving categories

```bash
# List the categories in a taxonomy
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/categories?taxonomyId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"

# Retrieve one category
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/categories/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The list supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `taxonomyId`, `includeMetadata`, and `fields`. A `GET` by ID returns the summary, an `ETag` header, and `links` to the item, its library, and its parent:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "type": "Category",
  "name": "smartphones",
  "title": "Smartphones",
  "description": "Mobile phones and accessories",
  "status": "PUBLISHED",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content",
  "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "parentType": "CATEGORY",
  "links": [
    { "rel": "self", "href": "/dx/api/wcm/v3/categories/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "type": "application/json" },
    { "rel": "library", "href": "/dx/api/wcm/v3/libraries/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "type": "application/json" },
    { "rel": "parent", "href": "/dx/api/wcm/v3/categories/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "type": "application/json" }
  ]
}
```

## Updating and deleting a category

```bash
# Update
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "xxxxxxxxxxxxxxxx"' \
  -d '{
    "name": "smartphones",
    "title": "Smartphones",
    "description": "Updated smartphones category"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Delete
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/categories/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The update returns `200` with the updated category and a new `ETag` header. The delete returns `204`, and a later `GET` returns `404`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
