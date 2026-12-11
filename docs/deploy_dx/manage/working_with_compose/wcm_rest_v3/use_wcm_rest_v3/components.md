# Managing components

Components are reusable building blocks that content can reference. This guide shows how to create, retrieve, list, update, and delete components with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/components` | Lists components. |
| `POST` | `/components` | Creates a component. |
| `GET` | `/components/{id}` | Returns a component by ID. |
| `PUT` | `/components/{id}` | Replaces a component. |
| `PATCH` | `/components/{id}` | Updates component properties you specify. |
| `DELETE` | `/components/{id}` | Removes a component. |

`PUT` and `PATCH` require the `ETag` value from a previous `GET` of the component in an `If-Match` header.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

## Listing components

To retrieve a list of the short text components in a library:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/components?libraryId=<LIBRARY_ID>&type=ShortText&limit=10"
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library.

This request supports `libraryId`, `type`, `offset`, `limit`, and `includeMetadata`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters).

## Retrieving a specific component

To retrieve details of a specific component by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/components/<COMPONENT_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<COMPONENT_ID>`: The ID of the component.

The API returns the component summary (`id`, `name`, `type`, `title`, `status`, `libraryId`, `libraryName`, `path`, and `lastModified`).

To include the type-specific properties in the response, add `?fields=data` to the request. The response then contains only the `data` object.

## Creating components

The API supports the following component types. Set `type` to one of these values and put the type-specific properties in the `data` object:

- [Short text](#short-text-component)
- [Rich text](#rich-text-component)
- [Image](#image-component)
- [Stylesheet](#stylesheet-component)
- [Navigator](#navigator-component)
- [Menu](#menu-component)

The `data` properties depend on the component type:

| Type | `data` properties |
|------|-------------------|
| `ShortText` | `text` (at most 250 characters) |
| `RichText` | `text` |
| `Image` | `fileName`, `alternateText`, `imageWidth`, `imageHeight`, `imageBorder`, `htmlTagName`, `resourceBinary` (Base64, write-only), `resourceUri` (read-only), `renditionList` |
| `Stylesheet` | `mediaType`, `styleSheetType`, `title`, `fileName`, `content` |
| `Navigator` | `startType`, `selectedStartArea`, `includeStart`, `ancestorLevel`, `descendantLevel`, `precedingSiblingsLevel`, `postSiblingsLevel`, `showSite`, `showContent`, `expandCurrent`, `expandToCurrent`, `queryStringOverride`, `queryString`, `resultsPerPage`, `startPage`, `maxPages`, `readAheadPages`, and the layout properties |
| `Menu` | `sortKeyOne`, `sortKeyTwo`, `sortKeyThree`, `ascendingOrder`, `ascendingOrder1stKey`, `ascendingOrder2ndKey`, `ascendingOrder3rdKey`, `siteAreas`, `templates`, `categories`, `keywords`, `excludeCurrentContent`, `includeCategoryAncestors`, `includeCategoryDescendants`, `includeAllCategories`, `resultsPerPage`, `startPage`, `maxPages`, `readAheadPages`, and the layout properties |

The layout properties are `headerLayout`, `footerLayout`, `resultsLayout`, `noResultsLayout`, and `separatorLayout`. They hold the markup that `Navigator` and `Menu` components render around and between their results. For example, a `Menu` can use `headerLayout` and `footerLayout` to open and close a table, and `resultsLayout` to render one row for each result. `noResultsLayout` renders when there are no results.

The `renditionList` property contains an `imageRendition` array of the renditions of the image. It is an empty array when the image has no renditions.

### Short text component

To create a short text component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "greeting",
    "title": { "lang": "en", "value": "Greeting" },
    "type": "ShortText",
    "libraryId": "<LIBRARY_ID>",
    "data": { "text": "Hello" }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.

The API returns `201 Created` and the new component:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "greeting",
  "type": "ShortText",
  "status": "PUBLISHED",
  "data": { "text": "Hello" }
}
```

`<COMPONENT_ID>`: The ID of the new component.

!!!note
    A `text` value longer than 250 characters returns a `400` error with the message `text length cannot exceed 250 characters`.

For more information about the `data` properties of a short text component, refer to [Creating components](#creating-components).

### Rich text component

To create a rich text component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "welcome-text",
    "title": { "lang": "en", "value": "Welcome text" },
    "type": "RichText",
    "libraryId": "<LIBRARY_ID>",
    "data": { "text": "<p>Hello <strong>world</strong></p>" }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.

The API returns `201 Created` and the new component:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "welcome-text",
  "title": { "lang": "en", "value": "Welcome text" },
  "type": "RichText",
  "libraryId": "<LIBRARY_ID>",
  "status": "PUBLISHED",
  "data": { "text": "<p>Hello <strong>world</strong></p>" }
}
```

`<COMPONENT_ID>`: The ID of the new component.

For more information about the `data` properties of a rich text component, refer to [Creating components](#creating-components).

### Image component

To create an image component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-icon",
    "title": { "lang": "en", "value": "Site icon" },
    "type": "Image",
    "libraryId": "<LIBRARY_ID>",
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

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.

The API returns `201 Created` and the new component. The `data` object in the response does not include `fileName`:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "site-icon",
  "title": { "lang": "en", "value": "Site icon" },
  "type": "Image",
  "libraryId": "<LIBRARY_ID>",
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

`<COMPONENT_ID>`: The ID of the new component.

For more information about the `data` properties of an image component, refer to [Creating components](#creating-components).

### Stylesheet component

To create a stylesheet component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-style",
    "title": { "lang": "en", "value": "Site style" },
    "type": "Stylesheet",
    "libraryId": "<LIBRARY_ID>",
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

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.
- `mediaType`: The media type of the stylesheet. The accepted values are `Unspecified`, `Aural`, `Braille`, `Handheld`, `Print`, `Projection`, `Screen`, `TTY`, `TV`, and `All`.
- `styleSheetType`: The type of the stylesheet. The accepted values are `Preferred`, `Alternate`, and `Persistent`.

!!!note
    Values are case-sensitive. For example, `Screen` is accepted, and `screen` returns a `400` error with the message `Invalid mediaType: screen`.

The API returns `201 Created` and the new component:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "site-style",
  "title": { "lang": "en", "value": "Site style" },
  "type": "Stylesheet",
  "libraryId": "<LIBRARY_ID>",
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

`<COMPONENT_ID>`: The ID of the new component.

For more information about the `data` properties of a stylesheet component, refer to [Creating components](#creating-components).

### Navigator component

To create a navigator component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-navigator",
    "title": { "lang": "en", "value": "Site navigator" },
    "type": "Navigator",
    "libraryId": "<LIBRARY_ID>",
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

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.
- `startType`: The start type of the navigator. The accepted values are `TOP`, `CURRENT_CONTENT`, `CURRENT_SITEAREA`, `SELECTED`, `PORTAL_CONTEXT`, `PORTAL_MAPPING`, and `QUERY_STRING`.

!!!note
    Values are case-sensitive. An unsupported value returns a `400` error.

The API returns `201 Created` and the new component. The response includes defaults for the `data` properties that you did not send:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "site-navigator",
  "title": { "lang": "en", "value": "Site navigator" },
  "type": "Navigator",
  "libraryId": "<LIBRARY_ID>",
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

- `<COMPONENT_ID>`: The ID of the new component.
- `CURRENT_SITE_AREA`: The value that the response returns when `startType` is `CURRENT_SITEAREA`.

For more information about the `data` properties of a navigator component, refer to [Creating components](#creating-components).

### Menu component

To create a menu component:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "site-menu",
    "title": { "lang": "en", "value": "Site menu" },
    "type": "Menu",
    "libraryId": "<LIBRARY_ID>",
    "data": {
      "sortKeyOne": "title",
      "ascendingOrder": true,
      "resultsPerPage": 10,
      "startPage": 1
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/components
```

- `your-dx-host`: The DX Compose host name.
- `<LIBRARY_ID>`: The ID of the library that the component belongs to.

The API returns `201 Created` and the new component. The response includes defaults for the `data` properties that you did not send:

```json
{
  "id": "<COMPONENT_ID>",
  "name": "site-menu",
  "title": { "lang": "en", "value": "Site menu" },
  "type": "Menu",
  "libraryId": "<LIBRARY_ID>",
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

`<COMPONENT_ID>`: The ID of the new component.

For more information about the `data` properties of a menu component, refer to [Creating components](#creating-components).

## Deleting a component

To delete a component:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/components/<COMPONENT_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<COMPONENT_ID>`: The ID of the component.

The API returns `204 No Content`.

???+ info "Related information"
    [Managing presentation templates](presentation_templates.md)
