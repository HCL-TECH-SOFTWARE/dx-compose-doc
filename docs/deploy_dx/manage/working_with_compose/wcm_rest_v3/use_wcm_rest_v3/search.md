# Managing WCM search

Search finds content across all resources. This guide shows how to query by keyword and filter the results by library with the Web Content Manager (WCM) REST API v3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/search` | Searches across WCM resources. |

## Searching across resources

To search for content across all resources:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/search?q=welcome&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `q`: The search keyword.

## Filtering by library

To search within a specific library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/search?q=article&libraryId=<LIBRARY_ID>"
```

- `your-dx-host`: The DX Compose host name.
- `q`: The search keyword.
- `<LIBRARY_ID>`: The ID of the library to search.

???+ info "Related information"
    [Managing WCM content](content.md)
