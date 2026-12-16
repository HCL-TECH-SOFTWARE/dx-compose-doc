# Configuring WCM REST API V3

You can use Web Content Manager (WCM) REST V3 APIs to manage web content. The REST service for WCM V3 provides modern, standards-based access to content items, libraries, site areas, and other WCM resources. WCM REST V3 APIs are built on Java API for RESTful Web Services (JAX-RS) 2.1 and OpenAPI 3.0 standards, providing a cleaner and more efficient alternative to previous API versions.

## Authentication

WCM API V3 supports two authentication methods:

### HTTP Basic authentication

Use HTTP basic authentication for programmatic access through REST clients, command-line tools, or automated scripts. Pass standard user credentials in the request header. For example, to retrieve a list of WCM libraries using `curl`:

```bash
curl -u user:password \
  https://your-dx-host/dx/api/wcm/v3/libraries
```

- Use `-k` only when testing against a development host with an untrusted TLS certificate. Do not disable certificate verification in production.
- A `curl` command copied from the API Explorer uses your browser session cookie, so add `-u user:password` before running it outside the browser.

### Single Sign-On

Use Single Sign-On (SSO) for interactive API testing in the API Explorer or custom web applications running within the same domain. The browser passes the Lightweight Third-Party Authentication (LTPA) token cookie automatically.

To authenticate using SSO:

1. Sign in to your HCL Digital Experience (DX) Compose environment in a web browser.
2. Open the API Explorer in the same browser session.

## Endpoints

```url
https://<dx-host>:<port>/dx/api/wcm/v3
```

- `<dx-host>`: The environment hostname.
- `<port>`: The port number.

| Resource | Endpoint | Description |
|----------|----------|-------------|
| Categories | `/categories` | Manages WCM categories |
| Components | `/components` | Manages components |
| Content Templates | `/content-templates` | Manages content templates |
| Contents | `/contents` | Manages content items |
| Item References | `/references` | Manages item references |
| Libraries | `/libraries` | Manages WCM libraries |
| Page References | `/contents/{id}/page-references` | Manages page references |
| Presentation Templates | `/presentation-templates` | Manages presentation templates |
| Project Templates | `/project-templates` | Manages project templates |
| Projects | `/projects` | Manages projects |
| Search | `/search` | Searches across WCM resources |
| Site Areas | `/site-areas` | Manages site areas |
| Taxonomies | `/taxonomies` | Manages taxonomies |

For details on how to view complete list of endpoints, refer to [Testing an endpoint](#testing-an-endpoint) section.

## API Explorer

The WCM API V3 includes a built-in Swagger UI-based API Explorer for interactive testing and documentation. Access the interactive API Explorer at `/dx/api/wcm/v3/explorer/` on the DX Compose host to test endpoints and inspect OpenAPI specifications directly in the browser. Use the interface to perform the following tasks:

The canonical OpenAPI document served by the same host is `/dx/api/wcm/v3/specs/openapi.json`. Use it for endpoint-specific parameter descriptions and request/response schemas.

- Execute live HTTP requests against server endpoints.
- Inspect auto-generated OpenAPI 3.0 schemas and data models.
- Review request parameters, header requirements, and payload structures.
- View formatted HTTP response status codes and JSON payloads.

### Testing an endpoint

1. Sign in to the DX Compose server's web UI in the same browser to use your session cookie, or select **Authorize** and enter DX Compose credentials for HTTP Basic authentication.
2. Browse to an endpoint (for example **Libraries > GET /libraries**).
3. Select **Try it out**.
4. Set parameters (for example `limit=10`).
5. Select **Execute**.
6. View the response with actual data.

For example, to show a list of libraries:

1. Navigate to the API Explorer.
2. Expand the **Libraries** section.
3. Select **GET /libraries**.
4. Select **Try it out**.
5. Set **limit** to `10`.
6. Select **Execute**.
7. View the response showing your WCM libraries.

## Common query parameters

All WCM API V3 list endpoints support standard query parameters:

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `offset` | int | Zero-based starting index for pagination. | `?offset=0` |
| `limit` | int | Maximum number of items per page. Allowed values are `1` to `1000`, and the default is `100`. | `?limit=50` |
| `page` | int | Page number for pagination. A positive value overrides `offset` and `limit`, so use either `page` and `pageSize` or `offset` and `limit`, not both. | `?page=2` |
| `pageSize` | int | Number of items per page. A positive value overrides `offset` and `limit`. | `?pageSize=25` |
| `fields` | string | Comma-separated list of resource-specific fields. Refer to the OpenAPI parameter for each endpoint. | `?fields=id,name,title` (libraries) |
| `includeMetadata` | boolean | Specifies whether to include full metadata, such as creator and workflow details. | `?includeMetadata=true` |
| `libraryId` | string | Filters results by library for resources such as content items and site areas. Replace `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` with universally unique identifiers (UUIDs) from your DX Compose environment. | `?libraryId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |

### Paging through results

To page through large result sets:

```bash
# First page
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents?offset=0&limit=20"

# Second page
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents?offset=20&limit=20"
```

`your-dx-host`: The DX Compose host name.

### Requesting specific fields

To reduce the payload size, request only specific fields:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/libraries?fields=id,name,title&limit=50"
```

`your-dx-host`: The DX Compose host name.

The API returns only the requested fields in `items`, with `pagination` and `links`:

```json
{
  "pagination": {
    "offset": 0,
    "limit": 50,
    "total": 1
  },
  "links": {
    "self": "/dx/api/wcm/v3/libraries?fields=id,name,title&offset=0&limit=50",
    "first": "/dx/api/wcm/v3/libraries?fields=id,name,title&offset=0&limit=50",
    "last": "/dx/api/wcm/v3/libraries?fields=id,name,title&offset=0&limit=50"
  },
  "items": [
    {
      "id": "<LIBRARY_ID>",
      "name": "web content",
      "title": "Web Content"
    }
  ]
}
```

`<LIBRARY_ID>`: The ID of the library.

### Including metadata

To request metadata, such as creator and workflow details:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/contents/<CONTENT_ID>?includeMetadata=true"
```

- `your-dx-host`: The DX Compose host name.
- `<CONTENT_ID>`: The ID of the content item.

## Usage examples

For practical examples of CRUD operations on each resource, refer to [Using WCM REST API V3](use_wcm_rest_v3/index.md).

## Virtual portal support

WCM API V3 automatically detects Virtual Portal (VP) context from the request:

- Hostname-based requests

    ```url
    https://vp1.example.com/dx/api/wcm/v3/libraries
    ```

- Context-based requests

    ```url
    https://example.com/wps/myconnect/dx/api/wcm/v3/libraries
    ```

- Base portal requests

    ```url
    https://example.com/dx/api/wcm/v3/libraries
    ```

!!!note
    You can specify a virtual portal in the API explorer using a query parameter: `/dx/api/wcm/v3/explorer/?virtualPortal=myVP`

## Response format

WCM API V3 responses use a consistent structure.

The following example shows a single-resource response, where `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` represents a UUID from your DX Compose environment:

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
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

The following example shows a collection response with two items from a 10-item page:

```json
{
  "pagination": {
    "offset": 0,
    "limit": 10,
    "total": 25
  },
  "links": {
    "self": "/dx/api/wcm/v3/libraries?offset=0&limit=10",
    "first": "/dx/api/wcm/v3/libraries?offset=0&limit=10",
    "last": "/dx/api/wcm/v3/libraries?offset=20&limit=10",
    "next": "/dx/api/wcm/v3/libraries?offset=10&limit=10"
  },
  "items": [
    {
      "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "name": "web content",
      "title": "Web Content",
      "type": "Library",
      "enabled": true,
      "allowDeletion": true,
      "lastModified": "Wed, 26 Aug 2026 16:44:07.820Z"
    },
    {
      "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "name": "marketing",
      "title": "Marketing",
      "type": "Library",
      "enabled": true,
      "allowDeletion": true,
      "lastModified": "Wed, 26 Aug 2026 15:30:00.000Z"
    }
  ]
}
```

## Next steps

- Try the API Explorer.
- Explore [WCM REST V3 usage examples](use_wcm_rest_v3/index.md).
- [Troubleshoot request errors](troubleshooting.md).

???+ info "Related information"
    - [REST service for WCM V2 APIs](../../../../manage_content/wcm_development/wcm_rest_v2.md)
    - [HCL Experience API](https://help.hcl-software.com/digital-experience/9.5/latest/extend_dx/apis/hcl_experience_api/){target="_blank"}
    - [REST API Explorers](https://help.hcl-software.com/digital-experience/9.5/latest/extend_dx/apis/hcl_experience_api/api_explorers/){target="_blank"}
