# Managing project templates with WCM REST API v3

This guide describes how to use the Web Content Manager (WCM) REST API v3 project templates endpoints, which are new in CF240. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /project-templates`; `GET`, `PUT`, `PATCH`, and `DELETE /project-templates/{id}`

A project template provides the default settings for new projects. To create a project from a template, set `projectTemplateId` in the request to create the project. An ID that cannot be resolved returns `400`. For the project endpoints, refer to [Managing projects with WCM REST API v3](projects.md).

## Creating a project template

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "campaign-template",
    "title": { "lang": "en", "value": "Campaign Template" },
    "description": { "lang": "en", "value": "Template for marketing campaigns" },
    "projectSettings": {
      "approvalRequiredFrom": "ALL_APPROVERS",
      "commentOnReview": "NEVER",
      "publishOption": "AUTOMATIC",
      "approvers": []
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/project-templates
```

Response (201 created, abbreviated):

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "campaign-template",
  "type": "ProjectTemplate",
  "title": { "lang": "en", "value": "Campaign Template" },
  "description": { "lang": "en", "value": "Template for marketing campaigns" },
  "projectSettings": {
    "approvers": [],
    "approvalRequiredFrom": "ALL_APPROVERS",
    "commentOnReview": "NEVER",
    "publishOption": "AUTOMATIC"
  }
}
```

`approvalRequiredFrom` is `ANY_APPROVER` or `ALL_APPROVERS`. `commentOnReview` is `NEVER` or `ALWAYS`. `publishOption` is `MANUAL`, `AUTOMATIC`, or `DATE`. To list approvers, use the same `approvers` format as for [projects](projects.md#creating-a-project).

## Listing project templates

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/project-templates?limit=10"
```

The list supports `offset`, `limit`, `page`, `pageSize`, `includeMetadata`, and `fields`. The response uses the same `pagination`, `links`, and `items` structure as the other list endpoints.

## Retrieving, updating, and deleting a project template

- `GET /project-templates/{id}` returns one project template.
- `PUT /project-templates/{id}` replaces a project template. The body has the same properties as the create request. `PATCH` changes only the properties that you send. Both require the `ETag` value from a previous `GET` in an `If-Match` header, as described in [Using Web Content Manager REST API v3](index.md#412-precondition-failed-etag-mismatch). The OpenAPI specification lists `428` for a missing `If-Match` header and `412` for a stale value.
- `DELETE /project-templates/{id}` removes a project template and returns `204`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
    - [Managing projects with WCM REST API v3](projects.md)
