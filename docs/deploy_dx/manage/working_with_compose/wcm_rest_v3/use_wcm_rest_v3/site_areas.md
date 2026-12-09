# Managing site areas

A site area organizes content items. This guide shows how to list and create site areas with the Web Content Manager (WCM) REST API v3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/site-areas` | Lists site areas. |
| `POST` | `/site-areas` | Creates a site area in a library. |

## Listing site areas

To retrieve a list of site areas from a library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/site-areas?libraryId=<LIBRARY_ID>"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Creating a site area

To create a new site area:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "articles",
    "title": "Articles",
    "libraryId": "<LIBRARY_ID>"
  }' \
  https://your-dx-host/dx/api/wcm/v3/site-areas
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the site area belongs to.

???+ info "Related information"
    - [Managing WCM libraries](libraries.md)
    - [Managing WCM content](content.md)
