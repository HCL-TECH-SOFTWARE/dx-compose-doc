# Managing projects with WCM REST API v3

This guide describes how to use the Web Content Manager (WCM) REST API v3 projects endpoints, which are new in CF240. For the basics (authentication, paging, fields, libraries, content, site areas, and search), refer to [Using Web Content Manager REST API v3](index.md). To try one call for each resource area, refer to the [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md).

!!!note
    Replace the `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` placeholders with IDs from your DX Compose environment. Use IDs returned by create requests in subsequent calls. The canonical list of operations, schemas, and examples is the OpenAPI specification at `https://your-dx-host/dx/api/wcm/v3/specs/openapi.json`, which you can also browse in the API Explorer.

## Operations at a glance

- `GET` and `POST /projects`; `GET`, `PUT`, `PATCH`, and `DELETE /projects/{id}`; `GET` and `POST /projects/{id}/items`; `DELETE /projects/{id}/items/{draftId}`; `POST /projects/{id}/submit-for-review`, `approve`, `reject`, `publish`, `withdraw-from-review`, and `withdraw-approval`

Projects group draft items so they can go through review and be published together. A project template provides the default settings for new projects; refer to [Managing project templates with WCM REST API v3](project_templates.md).

## Creating a project

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "name": "spring-campaign",
    "title": "Spring campaign",
    "projectSettings": {
      "approvers": [ { "distinguishedName": "<DN of an existing user or group>" } ],
      "approvalRequiredFrom": "ANY_APPROVER",
      "publishOption": "MANUAL"
    }
  }' \
  https://your-dx-host/dx/api/wcm/v3/projects
```

Replace `<DN of an existing user or group>` with the distinguished name of a user or group that exists in your environment.

Response (201 created, abbreviated): the project has `"status": "ACTIVE"` and the `projectSettings` that you sent.

- Optionally, set `projectTemplateId` to create the project from a project template. An ID that cannot be resolved returns `400`.
- Approvers are validated. An approver that cannot be resolved to a user or group returns `400` (`Approver '<dn>' could not be resolved to a user or group`). Each approver needs a non-blank `distinguishedName`.
- `approvalRequiredFrom` is `ANY_APPROVER` or `ALL_APPROVERS`. `commentOnReview` is `NEVER` or `ALWAYS`. `publishOption` is `MANUAL`, `AUTOMATIC`, or `DATE`.
- `publishOption` `DATE` without `projectSettings.publishDate` returns `400` (`publishOption DATE requires projectSettings.publishDate`).

## Adding and removing project items

Attach an item by sending its ID in `itemUri`:

```bash
curl -k -u user:password \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{ "itemUri": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" }' \
  https://your-dx-host/dx/api/wcm/v3/projects/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/items
```

A successful request returns `201`. A request without `itemUri` returns `400` (`itemUri is required`). Use `GET /projects/{id}/items` to list the items and `DELETE /projects/{id}/items/{draftId}` to detach one.

The item must use a workflow whose first stage has no publish action. Otherwise the request returns `409`: `WCM item cannot be attached to a Project because the first stage of its workflow contains a publish action`. The API has no endpoint to list workflows. To find the `workflowId` of a workflow, read it from an existing content item (`GET /contents/{id}`, or `GET /contents?includeMetadata=true`).

To create content with a workflow, send `workflowId` as a top-level property of the `POST /contents` request. A nested `workflow` object returns `400` (`A workflow is required`).

!!!note "Known limitation: draft items"
    A content item that is created with a workflow starts with `"status": "DRAFT"`. The `workflowStageId` property is read-only, and the V3 API has no endpoint that moves an item out of the draft state. You can attach the draft item to a project (`201`), but `submit-for-review` then returns `409` (`Project action is not allowed while Project items are still drafts: SUBMIT_FOR_REVIEW`). The items must leave the draft state through the workflow before you submit the project. This topic does not describe how to do that; moving an item through the workflow in the authoring UI was not verified.

## Project workflow actions

A project moves through the following states, which were observed on a CF240 build: `ACTIVE`, `REVIEW`, `PENDING`, `PUBLISHING`, and `PUBLISHED`.

| Action | Request | Observed behavior |
|---|---|---|
| Submit for review | `POST /projects/{id}/submit-for-review` | Moves an `ACTIVE` project to `REVIEW`. A project that still has draft items returns `409` (`Project action is not allowed while Project items are still drafts: SUBMIT_FOR_REVIEW`). |
| Withdraw from review | `POST /projects/{id}/withdraw-from-review` | Moves a project in `REVIEW` back to `ACTIVE`. |
| Approve | `POST /projects/{id}/approve` | Moves a project in `REVIEW` to `PENDING`. Send an optional `{ "comment": "..." }` body. With automatic publishing, the response can show `PENDING` while publishing completes asynchronously. Send `GET /projects/{id}` again to see the later state. |
| Reject | `POST /projects/{id}/reject` | Moves a project in `REVIEW` back to `ACTIVE`. |
| Withdraw approval | `POST /projects/{id}/withdraw-approval` | Withdraws the caller's approval of a project in review. Returns `409` in the states `ACTIVE` (`Action 'withdraw-approval' is not allowed for a Project in state ACTIVE`), `PENDING`, and `PUBLISHING`. A successful withdrawal was not verified. |
| Publish | `POST /projects/{id}/publish` | Moves a `PENDING` project to `PUBLISHED`. |

An action that is not allowed in the current project state returns `409`.

???+ info "Related information"
    - [Quickstart: WCM REST API v3](../quickstart_wcm_rest_v3.md)
    - [Using Web Content Manager REST API v3](index.md)
    - [Managing project templates with WCM REST API v3](project_templates.md)
