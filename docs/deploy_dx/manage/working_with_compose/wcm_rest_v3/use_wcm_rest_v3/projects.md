# Managing projects

A project bundles draft content items so that approvers can review and publish them together. This guide shows how to create a project, add items, and run workflow actions with the Web Content Manager (WCM) REST API V3.

## Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `GET` | `/projects` | Lists projects. |
| `POST` | `/projects` | Creates a project. |
| `GET` | `/projects/{id}` | Returns a project by ID. |
| `PUT` | `/projects/{id}` | Replaces a project. |
| `PATCH` | `/projects/{id}` | Updates project properties you specify. |
| `DELETE` | `/projects/{id}` | Removes a project. |
| `GET` | `/projects/{id}/items` | Lists the items in a project. |
| `POST` | `/projects/{id}/items` | Attaches an item to a project. |
| `DELETE` | `/projects/{id}/items/{draftId}` | Detaches an item from a project. |

`PUT` and `PATCH` require the `ETag` value from a previous `GET` of the project in an `If-Match` header.

!!!note
    A request without `If-Match` returns a `428 Precondition Required` error, and a stale `ETag` value returns a `412 Precondition Failed` error. For more information, refer to [HTTP status codes](../troubleshooting.md#http-status-codes).

For more information about the project workflow actions, refer to [Project workflow actions](#project-workflow-actions).

## Creating a project

To create a project:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "spring-campaign",
    "title": "Spring campaign",
    "projectSettings": {
      "approvers": [ { "distinguishedName": "<APPROVER_DN>" } ],
      "approvalRequiredFrom": "ANY_APPROVER",
      "publishOption": "MANUAL"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/projects
```

- `your-dx-host`: The DX Compose host name.
- `<APPROVER_DN>`: (Required) The distinguished name of a user or group that exists in your environment. An approver that does not match a user or group returns a `400` error with the message `Approver '<dn>' could not be resolved to a user or group`.
- `approvalRequiredFrom`: The approval requirement. The accepted values are `ANY_APPROVER` and `ALL_APPROVERS`.
- `commentOnReview`: The comment requirement for reviews. The accepted values are `NEVER` and `ALWAYS`.
- `publishOption`: The publishing option. The accepted values are `MANUAL`, `AUTOMATIC`, and `DATE`.
- `projectSettings.publishDate`: (Required if `publishOption` is `DATE`) The publishing date of the project. A request that omits the `publishDate` property returns a `400` error with the message `publishOption DATE requires projectSettings.publishDate`.
- `projectTemplateId`: The ID of the project template that supplies the default settings for the project. A value that does not match a project template returns a `400` error.

The API returns `201 Created` and the new project, with `"status": "ACTIVE"` and the `projectSettings` that you sent.

## Adding and removing project items

To attach an item, send the item ID in `itemUri`:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{ "itemUri": "<ITEM_ID>" }' \
  https://your-dx-host/dx/api/wcm/v3/projects/<PROJECT_ID>/items
```

- `your-dx-host`: The DX Compose host name.
- `<PROJECT_ID>`: The ID of the project.
- `<ITEM_ID>`: (Required) The ID of the item to add to the project. An item whose first workflow stage has a publish action returns a `409` error with the message `WCM item cannot be attached to a Project because the first stage of its workflow contains a publish action`. A request that omits the `itemUri` property returns a `400` error with the message `itemUri is required`.

The API returns `201 Created`.

For more information about creating content with a workflow and about draft items in projects, refer to [Creating content](content.md#creating-content) and [WCM REST API V3 limitations](../limitations.md#projects).

## Project workflow actions

A project moves through the states `ACTIVE`, `REVIEW`, `PENDING`, `PUBLISHING`, and `PUBLISHED`.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `POST` | `/projects/{id}/submit-for-review` | Moves an `ACTIVE` project to `REVIEW`. Returns a `409` error with the message `Project action is not allowed while Project items are still drafts: SUBMIT_FOR_REVIEW` when the project still has draft items. |
| `POST` | `/projects/{id}/withdraw-from-review` | Moves a project in `REVIEW` back to `ACTIVE`. |
| `POST` | `/projects/{id}/approve` | Moves a project in `REVIEW` to `PENDING`. Accepts an optional `{ "comment": "..." }` body. With automatic publishing, the response can show `PENDING` while publishing completes asynchronously. To check whether publishing finished, send `GET /projects/{id}` again. |
| `POST` | `/projects/{id}/reject` | Moves a project in `REVIEW` back to `ACTIVE`. |
| `POST` | `/projects/{id}/withdraw-approval` | Withdraws your approval of a project in `REVIEW`. Returns a `409` error (for example, `Action 'withdraw-approval' is not allowed for a Project in state ACTIVE`) when the project is `ACTIVE`, `PENDING`, or `PUBLISHING`. |
| `POST` | `/projects/{id}/publish` | Moves a `PENDING` project to `PUBLISHED`. |

An action that the current project state does not allow returns a `409` error.

???+ info "Related information"
    [Managing project templates](project_templates.md)
