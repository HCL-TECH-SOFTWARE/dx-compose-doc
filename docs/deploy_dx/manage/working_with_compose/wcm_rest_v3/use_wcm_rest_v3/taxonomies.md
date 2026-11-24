# Managing taxonomies with WCM REST API v3

This guide shows how to create, retrieve, list, update, and delete taxonomies with the Web Content Manager (WCM) REST API v3. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /taxonomies`; `GET`, `PUT`, `PATCH`, and `DELETE /taxonomies/{id}`

`PUT` and `PATCH` require the `ETag` value from a previous `GET` in an `If-Match` header. A request without `If-Match` returns `428`, and a stale value returns `412`. For details, refer to [412 Precondition Failed (ETAG mismatch)](index.md#412-precondition-failed-etag-mismatch).

A taxonomy is the top level of a category hierarchy. A taxonomy belongs to a library, so `libraryId` is required when you create one.

## Creating a taxonomy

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

Response (201 created, abbreviated). The `Location` and `ETag` response headers identify the new taxonomy and its version:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "type": "Taxonomy",
  "name": "product-categories",
  "title": { "lang": "en", "value": "Product Categories" },
  "description": { "lang": "en", "value": "Product classification taxonomy" },
  "status": "PUBLISHED",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content",
  "version": 1
}
```

You can also set `lang`, or provide `displayTitle`, `titleTextProviderName`, and `titleTextProviderKey` to use a National Language Support (NLS) text provider for the title. A second taxonomy with the same `name` in the same library returns `409`.

## Listing and retrieving taxonomies

```bash
# List the taxonomies in a library
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/taxonomies?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&limit=10"

# Retrieve one taxonomy
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

A `GET` by ID returns the compact summary and an `ETag` header:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "type": "Taxonomy",
  "name": "product-categories",
  "title": "Product Categories",
  "description": "Product classification taxonomy",
  "status": "PUBLISHED",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "libraryName": "web content",
  "childIds": []
}
```

The list supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`.

## Updating a taxonomy

```bash
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "xxxxxxxxxxxxxxxx"' \
  -d '{
    "name": "product-categories",
    "title": "Product Categories",
    "description": "Updated product classification taxonomy"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The response is `200` with the updated taxonomy, an incremented `version`, and a new `ETag` header. Use `PATCH` with only the changed properties to leave other properties untouched.

## Deleting a taxonomy

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

The response is `204` with no body. A later `GET` returns `404`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
