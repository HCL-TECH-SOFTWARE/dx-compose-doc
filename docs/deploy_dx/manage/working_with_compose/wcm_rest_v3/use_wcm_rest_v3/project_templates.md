# Managing project templates

A project template provides the default settings for new projects. This guide shows how to list, retrieve, create, and delete project templates with the Web Content Manager (WCM) REST API V3. For more information about creating a project from a project template, refer to [Creating a project](projects.md#creating-a-project).

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/project-templates` | Lists project templates. |
| `POST` | `/project-templates` | Creates a project template. |
| `GET` | `/project-templates/{id}` | Returns a project template by ID. |
| `PUT` | `/project-templates/{id}` | Replaces a project template. |
| `PATCH` | `/project-templates/{id}` | Updates project template properties you specify. |
| `DELETE` | `/project-templates/{id}` | Removes a project template. |

`PUT` and `PATCH` require the `ETag` value from a previous `GET` of the project template in an `If-Match` header. The `PUT` body has the same properties as the create request.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

## Listing project templates

To retrieve a list of project templates:

```bash
curl -k -u user:password \
  "https://your-dx-host/dx/api/wcm/v3/project-templates?limit=10"
```

`your-dx-host`: The DX Compose host name.

This request supports `offset`, `limit`, `page`, `pageSize`, `includeMetadata`, and `fields`. For more information about the supported query parameters, refer to [Common query parameters](../configure_wcm_rest_v3.md#common-query-parameters). The API returns the same `pagination`, `links`, and `items` structure as the other list endpoints.

## Retrieving a specific project template

To retrieve details of a specific project template by ID:

```bash
curl -k -u user:password \
  https://your-dx-host/dx/api/wcm/v3/project-templates/<PROJECT_TEMPLATE_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<PROJECT_TEMPLATE_ID>`: The ID of the project template.

## Creating a project template

To create a project template:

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

- `your-dx-host`: The DX Compose host name.
- `approvalRequiredFrom`: The approval requirement. The accepted values are `ANY_APPROVER` and `ALL_APPROVERS`.
- `commentOnReview`: The comment requirement for reviews. The accepted values are `NEVER` and `ALWAYS`.
- `publishOption`: The publishing option. The accepted values are `MANUAL`, `AUTOMATIC`, and `DATE`.
- `approvers`: The users and groups that approve the project. Each approver needs a `distinguishedName`. For more information, refer to [Creating a project](projects.md#creating-a-project).

The API returns `201 Created` and the new project template:

```json
{
  "id": "<PROJECT_TEMPLATE_ID>",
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

`<PROJECT_TEMPLATE_ID>`: The ID of the new project template.

## Deleting a project template

To delete a project template:

```bash
curl -k -u user:password \
  -X DELETE \
  https://your-dx-host/dx/api/wcm/v3/project-templates/<PROJECT_TEMPLATE_ID>
```

- `your-dx-host`: The DX Compose host name.
- `<PROJECT_TEMPLATE_ID>`: The ID of the project template.

The API returns `204 No Content`.

???+ info "Related information"
    [Managing projects](projects.md)
