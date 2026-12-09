# Managing WCM libraries

A library organizes web content. This guide shows how to list, retrieve, create, update, and delete libraries with the Web Content Manager (WCM) REST API v3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/libraries` | Lists libraries. |
| `POST` | `/libraries` | Creates a library. |
| `GET` | `/libraries/{id}` | Returns a library by ID. |
| `PATCH` | `/libraries/{id}` | Updates library properties you specify. |
| `DELETE` | `/libraries/{id}` | Removes a library. |

## Listing all libraries

To retrieve a list of all WCM libraries:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/libraries?limit=10"
```

`your-dx-host`: The DX Compose host name.

This request supports `offset`, `limit`, `page`, `pageSize`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

The API returns the libraries in `items`, with `pagination` and `links`:

```json
{
  "pagination": {
    "offset": 0,
    "limit": 10,
    "total": 1
  },
  "links": {
    "self": "/dx/api/wcm/v3/libraries?offset=0&limit=10",
    "first": "/dx/api/wcm/v3/libraries?offset=0&limit=10",
    "last": "/dx/api/wcm/v3/libraries?offset=0&limit=10"
  },
  "items": [
    {
      "id": "<LIBRARY_ID>",
      "name": "web content",
      "title": "Web Content",
      "titleTextProviderName": "com.ibm.wps.plugins.WebResourcesTextProvider",
      "titleTextProviderKey": "OOB_WEB_CONTENT_LIBRARY",
      "type": "Library",
      "enabled": true,
      "allowDeletion": true,
      "lastModified": "Wed, 26 Aug 2026 16:44:07.820Z"
    }
  ]
}
```

`<LIBRARY_ID>`: The ID of the library.

## Retrieving a specific library

To retrieve details of a specific library by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/libraries/<LIBRARY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

The API returns the library:

```json
{
  "id": "<LIBRARY_ID>",
  "name": "web content",
  "title": "Web Content",
  "titleTextProviderName": "com.ibm.wps.plugins.WebResourcesTextProvider",
  "titleTextProviderKey": "OOB_WEB_CONTENT_LIBRARY",
  "type": "Library",
  "enabled": true,
  "allowDeletion": true,
  "lastModified": "Wed, 26 Aug 2026 16:44:07.820Z"
}
```

## Creating a new library

To create a new WCM library:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-library",
    "title": "My Library",
    "description": "A new WCM library"
  }' \
  https://your-dx-host/dx/api/wcm/v3/libraries
```

`your-dx-host`: The DX Compose host name.

The API returns `201 Created` and the new library:

```json
{
  "id": "<LIBRARY_ID>",
  "name": "my-library",
  "title": "My Library",
  "description": "A new WCM library",
  "type": "Library",
  "enabled": true,
  "allowDeletion": true,
  "lastModified": "Wed, 04 Sep 2026 15:30:00.000Z"
}
```

`<LIBRARY_ID>`: The ID of the new library.

## Updating a library

To update specific fields of a library using `PATCH`:

```bash
# First, get the ETag
ETAG=$(curl -s -I -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/libraries/<LIBRARY_ID> | \
  grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')

# Then update with PATCH
curl -k -u user:password \
  -X PATCH \
  -H "Content-Type: application/merge-patch+json" \
  -H "If-Match: $ETAG" \
  -d '{
    "description": "Updated description"
  }' \
  https://your-dx-host/dx/api/wcm/v3/libraries/<LIBRARY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

The API returns `200 OK` and the updated library:

```json
{
  "id": "<LIBRARY_ID>",
  "name": "my-library",
  "title": "My Library",
  "description": "Updated description",
  "type": "Library",
  "enabled": true,
  "allowDeletion": true,
  "lastModified": "Wed, 04 Sep 2026 15:35:00.000Z"
}
```

## Deleting a library

To delete a library:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/libraries/<LIBRARY_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

The API returns `204 No Content`.

???+ info "Related information"
    - [Managing site areas](site_areas.md)
    - [Managing WCM content](content.md)
