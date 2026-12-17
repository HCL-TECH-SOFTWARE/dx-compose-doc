# Managing taxonomies

Taxonomies are the top level of a category hierarchy. This guide shows how to create, retrieve, list, update, and delete taxonomies with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/taxonomies` | Lists taxonomies. |
| `POST` | `/taxonomies` | Creates a taxonomy in a library. |
| `GET` | `/taxonomies/{id}` | Returns a taxonomy by ID. |
| `PUT` | `/taxonomies/{id}` | Replaces a taxonomy. |
| `PATCH` | `/taxonomies/{id}` | Updates taxonomy properties you specify. |
| `DELETE` | `/taxonomies/{id}` | Removes a taxonomy. |

## Listing taxonomies

To retrieve a list of the taxonomies in a library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/taxonomies?libraryId=<LIBRARY_ID>&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Retrieving a specific taxonomy

To retrieve details of a specific taxonomy by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/<TAXONOMY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<TAXONOMY_ID>`: The ID of the taxonomy.

The API returns the taxonomy summary and an `ETag` header:

```json
{
  "id": "<TAXONOMY_ID>",
  "type": "Taxonomy",
  "name": "product-categories",
  "title": "Product Categories",
  "description": "Product classification taxonomy",
  "status": "PUBLISHED",
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content",
  "childIds": []
}
```

`<LIBRARY_ID>`: The ID of the library that contains the taxonomy.

## Creating a taxonomy

To create a taxonomy in a library:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "product-categories",
    "title": "Product Categories",
    "description": "Product classification taxonomy",
    "libraryId": "<LIBRARY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: (Required) The ID of the library that the taxonomy belongs to.

The API returns `201 Created` and the new taxonomy. The `Location` and `ETag` response headers identify the taxonomy and its version:

```json
{
  "id": "<TAXONOMY_ID>",
  "type": "Taxonomy",
  "name": "product-categories",
  "title": { "lang": "en", "value": "Product Categories" },
  "description": { "lang": "en", "value": "Product classification taxonomy" },
  "status": "PUBLISHED",
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content",
  "version": 1
}
```

`<TAXONOMY_ID>`: The ID of the new taxonomy.

!!!note
    - To use a National Language Support (NLS) text provider for the title, provide `displayTitle`, `titleTextProviderName`, and `titleTextProviderKey`.
    - A second taxonomy with the same `name` in the same library returns a `409` error.

## Updating a taxonomy

To update a taxonomy using `PUT`:

```bash
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "<ETAG>"' \
  -d '{
    "name": "product-categories",
    "title": "Product Categories",
    "description": "Updated product classification taxonomy"
  }' \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/<TAXONOMY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<ETAG>`: The `ETag` value from a previous `GET` of the taxonomy.
- `<TAXONOMY_ID>`: The ID of the taxonomy.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

The API returns `200 OK`, the updated taxonomy with an incremented `version`, and a new `ETag` header.

To update a taxonomy without changing other properties, use `PATCH` with only the updated properties.

## Deleting a taxonomy

To delete a taxonomy:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/taxonomies/<TAXONOMY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<TAXONOMY_ID>`: The ID of the taxonomy.

The API returns `204 No Content`. A `GET` request for the deleted taxonomy then returns `404 Not Found`.

???+ info "Related information"
    [Managing categories](categories.md)
