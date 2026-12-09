# Managing references

A reference links an item to another item or portal page. This guide shows how to list page references and item references with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/contents/{id}/page-references` | Returns the portal pages that reference a content item. |
| `GET` | `/references` | Returns the items that reference a WCM item or that the WCM item references. |

## Listing page references

To list the portal pages that reference a content item:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents/<CONTENT_ID>/page-references?offset=0&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<CONTENT_ID>`: The ID of the content item.

This request supports `offset` and `limit`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters). The API returns an empty list when no portal page references the content item.

## Listing item references

To list the items that reference a WCM item:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/references?uuid=<ITEM_ID>&direction=inbound"
```

- `your-dx-host`: The DX Compose host name.
- `<ITEM_ID>`: (Required) The ID of the WCM item.
- `direction`: The direction of the references. The accepted values are `inbound`, for the items that reference the WCM item, and `outbound`, for the items that the WCM item references. Any other value returns a `400` error.

???+ info "Related information"
    [Managing WCM content](content.md)
