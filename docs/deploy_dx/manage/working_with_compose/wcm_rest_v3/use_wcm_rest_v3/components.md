# Managing components with WCM REST API v3

This guide describes how to use the Web Content Manager (WCM) REST API v3 components endpoints, which are new in CF240. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET /components`, `POST /components`, `GET`, `PUT`, `PATCH`, and `DELETE /components/{id}`

Components are reusable building blocks that content can reference. The API supports these component types: `Image`, `Menu`, `Navigator`, `RichText`, `ShortText`, and `Stylesheet`. Set the `type` property when you create a component. The type-specific properties go in the `data` object.

## Listing components

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/components?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&type=ShortText&limit=10"
```

The supported query parameters are `libraryId`, `type`, `offset`, `limit`, and `includeMetadata`.

## Creating a component

To create a short text component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "greeting",
    "title": { "lang": "en", "value": "Greeting" },
    "type": "ShortText",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": { "text": "Hello" }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "greeting",
  "type": "ShortText",
  "status": "PUBLISHED",
  "data": { "text": "Hello" }
}
```

The `data` properties depend on the component type:

| Type | `data` properties |
|---|---|
| `ShortText` | `text` (at most 250 characters) |
| `RichText` | `text` |
| `Image` | `fileName`, `alternateText`, `imageWidth`, `imageHeight`, `imageBorder`, `htmlTagName`, `resourceBinary` (Base64, write-only), `resourceUri` (read-only) |
| `Stylesheet` | `mediaType`, `styleSheetType`, `title`, `fileName`, `content` |
| `Navigator` | `startType`, `selectedStartArea`, `includeStart`, `ancestorLevel`, `descendantLevel`, `precedingSiblingsLevel`, `postSiblingsLevel`, `showSite`, `showContent`, `expandCurrent`, `expandToCurrent`, `queryStringOverride`, `queryString`, layout properties, and paging properties |
| `Menu` | sort keys and sort order flags, `siteAreas`, `templates`, `categories`, `keywords`, category inclusion flags, layout properties, and paging properties |

Accepted values for enumerated properties:

- `styleSheetType`: `Preferred`, `Alternate`, `Persistent`.
- `mediaType`: `Unspecified`, `Aural`, `Braille`, `Handheld`, `Print`, `Projection`, `Screen`, `TTY`, `TV`, `All`.
- `startType`: `TOP`, `CURRENT_CONTENT`, `CURRENT_SITEAREA`, `SELECTED`, `PORTAL_CONTEXT`, `PORTAL_MAPPING`, `QUERY_STRING`.

An unsupported value returns `400` with a message such as `Invalid mediaType: Bogus`. Values are case-sensitive. A `ShortText` value longer than 250 characters returns `400` (`text length cannot exceed 250 characters`).

!!!note
    A Navigator created with `startType` `CURRENT_SITEAREA` returns the value `CURRENT_SITE_AREA` in the response.

## Creating components of other types

The request has the same shape for every type. Only `type` and `data` change. The following examples create one component of each of the other types.

### Rich text component

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "welcome-text",
    "title": { "lang": "en", "value": "Welcome text" },
    "type": "RichText",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": { "text": "<p>Hello <strong>world</strong></p>" }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "welcome-text",
  "title": { "lang": "en", "value": "Welcome text" },
  "type": "RichText",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "PUBLISHED",
  "data": { "text": "<p>Hello <strong>world</strong></p>" }
}
```

### Image component

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-icon",
    "title": { "lang": "en", "value": "Site icon" },
    "type": "Image",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": {
      "fileName": "icon.png",
      "imageBorder": 0,
      "imageHeight": 48,
      "imageWidth": 48,
      "alternateText": "Site icon",
      "htmlTagName": "img"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "site-icon",
  "title": { "lang": "en", "value": "Site icon" },
  "type": "Image",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "PUBLISHED",
  "data": {
    "imageBorder": 0,
    "imageHeight": 48,
    "imageWidth": 48,
    "alternateText": "Site icon",
    "htmlTagName": "img"
  }
}
```

The response `data` does not include `fileName`.

### Stylesheet component

The `mediaType` and `styleSheetType` values must come from the lists of accepted values in this topic. The values are case-sensitive: `Screen` is accepted, and `screen` returns `400` with `Invalid mediaType: screen`.

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-style",
    "title": { "lang": "en", "value": "Site style" },
    "type": "Stylesheet",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": {
      "mediaType": "Screen",
      "styleSheetType": "Preferred",
      "title": "Site style",
      "fileName": "site.css",
      "content": "body { margin: 0; }"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "site-style",
  "title": { "lang": "en", "value": "Site style" },
  "type": "Stylesheet",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "PUBLISHED",
  "data": {
    "mediaType": "Screen",
    "styleSheetType": "Preferred",
    "title": "Site style",
    "fileName": "site.css",
    "content": "body { margin: 0; }"
  }
}
```

### Navigator component

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-navigator",
    "title": { "lang": "en", "value": "Site navigator" },
    "type": "Navigator",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": {
      "startType": "CURRENT_SITEAREA",
      "includeStart": true,
      "descendantLevel": 1,
      "showContent": true,
      "resultsPerPage": 10,
      "startPage": 1
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "site-navigator",
  "title": { "lang": "en", "value": "Site navigator" },
  "type": "Navigator",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "PUBLISHED",
  "data": {
    "startType": "CURRENT_SITE_AREA",
    "includeStart": true,
    "queryStringOverride": false,
    "queryString": "",
    "ancestorLevel": 0,
    "descendantLevel": 1,
    "precedingSiblingsLevel": 0,
    "postSiblingsLevel": 0,
    "showSite": false,
    "showContent": true,
    "expandCurrent": false,
    "expandToCurrent": false,
    "resultsPerPage": 10,
    "startPage": 1,
    "maxPages": 10,
    "readAheadPages": 10
  }
}
```

The response returns `startType` as `CURRENT_SITE_AREA`, although you send `CURRENT_SITEAREA`. The response also includes defaults for the properties that you did not send.

### Menu component

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-menu",
    "title": { "lang": "en", "value": "Site menu" },
    "type": "Menu",
    "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "data": {
      "sortKeyOne": "title",
      "ascendingOrder": true,
      "resultsPerPage": 10,
      "startPage": 1
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "site-menu",
  "title": { "lang": "en", "value": "Site menu" },
  "type": "Menu",
  "libraryId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "PUBLISHED",
  "data": {
    "sortKeyOne": "title",
    "sortKeyTwo": "title",
    "sortKeyThree": "title",
    "ascendingOrder": true,
    "ascendingOrder1stKey": true,
    "ascendingOrder2ndKey": true,
    "ascendingOrder3rdKey": true,
    "excludeCurrentContent": false,
    "includeCategoryAncestors": false,
    "includeCategoryDescendants": false,
    "includeAllCategories": false,
    "resultsPerPage": 10,
    "startPage": 1,
    "maxPages": 10,
    "readAheadPages": 10
  }
}
```

The response includes defaults for the properties that you did not send.

## Retrieving, updating, and deleting a component

- `GET /components/{id}` returns the component summary (`id`, `name`, `type`, `title`, `status`, `libraryId`, `libraryName`, `path`, and `lastModified`).
- `PUT` replaces a component. `PATCH` changes only the properties that you send. Send the `ETag` value from a previous `GET` in an `If-Match` header, as described in [Using Web Content Manager REST API v3](index.md#412-precondition-failed-etag-mismatch).
- `DELETE` removes a component and returns `204`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
