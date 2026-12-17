# Managing categories

Categories are created under a taxonomy or under another category. This guide shows how to create, retrieve, list, update, and delete categories with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/categories` | Lists categories. |
| `POST` | `/categories` | Creates a category under a taxonomy or another category. |
| `GET` | `/categories/{id}` | Returns a category by ID. |
| `PUT` | `/categories/{id}` | Replaces a category. |
| `PATCH` | `/categories/{id}` | Updates category properties you specify. |
| `DELETE` | `/categories/{id}` | Removes a category. |

## Listing categories

To retrieve a list of the categories in a taxonomy:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/categories?taxonomyId=<TAXONOMY_ID>&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<TAXONOMY_ID>`: The ID of the taxonomy.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `taxonomyId`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Retrieving a specific category

To retrieve details of a specific category by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/categories/<CATEGORY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<CATEGORY_ID>`: The ID of the category.

The API returns the category summary, an `ETag` header, and `links` to the item, its library, and its parent:

```json
{
  "id": "<CATEGORY_ID>",
  "type": "Category",
  "name": "smartphones",
  "title": "Smartphones",
  "description": "Mobile phones and accessories",
  "status": "PUBLISHED",
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content",
  "parentId": "<PARENT_ID>",
  "parentType": "CATEGORY",
  "links": [
    { "rel": "self", "href": "/dx/api/wcm/v3/categories/<CATEGORY_ID>", "type": "application/json" },
    { "rel": "library", "href": "/dx/api/wcm/v3/libraries/<LIBRARY_ID>", "type": "application/json" },
    { "rel": "parent", "href": "/dx/api/wcm/v3/categories/<PARENT_ID>", "type": "application/json" }
  ]
}
```

- `<LIBRARY_ID>`: The ID of the library that contains the category.
- `<PARENT_ID>`: The ID of the parent category.

## Creating a category under a taxonomy

To create a category under a taxonomy:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "electronics",
    "title": "Electronics",
    "description": "Electronic products category",
    "parentId": "<PARENT_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

- `your-dx-host`: The DX Compose host name.
- `<PARENT_ID>`: (Required) The ID of the taxonomy that contains the category. A request that omits `parentId` returns a `400` error that identifies `parentId` as the invalid field.

The API returns `201 Created` and the new category:

```json
{
  "id": "<CATEGORY_ID>",
  "type": "Category",
  "name": "electronics",
  "title": { "lang": "en", "value": "Electronics" },
  "description": { "lang": "en", "value": "Electronic products category" },
  "status": "PUBLISHED",
  "libraryId": "<LIBRARY_ID>",
  "libraryName": "web content",
  "parentId": "<PARENT_ID>",
  "parentType": "TAXONOMY"
}
```

- `<CATEGORY_ID>`: The ID of the new category.
- `<LIBRARY_ID>`: The ID of the library that contains the category.

## Creating a nested category

To nest a category, set `parentId` to the ID of an existing category:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "smartphones",
    "title": "Smartphones",
    "description": "Mobile phones and accessories",
    "parentId": "<PARENT_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories
```

- `your-dx-host`: The DX Compose host name.
- `<PARENT_ID>`: (Required) The ID of the category that contains the new category.

The API returns `201 Created` and the new category with `"parentType": "CATEGORY"`.

## Updating a category

To update a category using `PUT`:

```bash
curl -k -u user:password \
  -X PUT \
  -H "Content-Type: application/json" \
  -H 'If-Match: "<ETAG>"' \
  -d '{
    "name": "smartphones",
    "title": "Smartphones",
    "description": "Updated smartphones category"
  }' \
  https://your-dx-host/dx/api/wcm/v3/categories/<CATEGORY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<ETAG>`: The `ETag` value from a previous `GET` of the category.
- `<CATEGORY_ID>`: The ID of the category.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

The API returns `200 OK`, the updated category, and a new `ETag` header.

## Deleting a category

To delete a category:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/categories/<CATEGORY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<CATEGORY_ID>`: The ID of the category.

The API returns `204 No Content`. A `GET` request for the deleted category then returns `404 Not Found`.

???+ info "Related information"
    [Managing taxonomies](taxonomies.md)
