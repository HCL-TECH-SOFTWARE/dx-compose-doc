# Managing WCM content

A content item stores the elements that an authoring template defines. This guide shows how to list, retrieve, and create content items with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/contents` | Lists content items. |
| `POST` | `/contents` | Creates a content item. |
| `GET` | `/contents/{id}` | Returns a content item by ID. |

## Listing content items

To retrieve a list of content items from a specific library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents?libraryId=<LIBRARY_ID>&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `offset`, `limit`, `page`, `pageSize`, `libraryId`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Retrieving specific content

To retrieve a specific content item:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/contents/<CONTENT_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<CONTENT_ID>`: The ID of the content item.

## Creating content

To create a new content item:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "welcome-article",
    "title": "Welcome Article",
    "libraryId": "<LIBRARY_ID>",
    "siteAreaId": "<SITE_AREA_ID>",
    "contentType": "Article"
  }' \
  https://your-dx-host/dx/api/wcm/v3/contents
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the content item belongs to.
- `<SITE_AREA_ID>`: The ID of the site area that contains the content item.
- `workflowId`: The top-level property that specifies the workflow ID. Passing a nested `workflow` object returns a `400` error with the message `A workflow is required`. Retrieve `workflowId` from an existing content item using `GET /contents/{id}` or `GET /contents?includeMetadata=true`. A content item that you create with a workflow starts with `"status": "DRAFT"`, and the `workflowStageId` property is read-only. For more information, refer to [WCM REST API V3 limitations](../limitations.md).

???+ info "Related information"
    - [Managing WCM libraries](libraries.md)
    - [Managing site areas](site_areas.md)
    - [Managing content templates](content_templates.md)
