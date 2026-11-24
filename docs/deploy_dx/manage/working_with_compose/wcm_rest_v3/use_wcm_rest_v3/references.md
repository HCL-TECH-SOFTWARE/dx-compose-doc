# Managing page references and item references with WCM REST API v3

This guide describes how to use the Web Content Manager (WCM) REST API v3 page references and item references endpoints, which are new in CF240. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET /contents/{id}/page-references`
- `GET /references`

- `GET /contents/{id}/page-references` lists the portal pages that reference a content item. It supports the `offset` and `limit` paging parameters. The result is an empty list when no page references the content.
- `GET /references` lists the items that reference a WCM item (`direction=inbound`) or that the item references (`direction=outbound`). The required query parameter is `uuid`, which is the ID of the item. Other `direction` values return `400`.

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/references?uuid=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&direction=inbound"
```

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
