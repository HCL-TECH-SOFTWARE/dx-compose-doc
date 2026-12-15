# Troubleshooting WCM REST API V3

This section provides guidance on resolving common errors while using the Web Content Manager (WCM) REST API V3.

## HTTP status codes

The API returns RFC 7807 Problem Details for errors. The following table lists the common HTTP status codes.

| Status | Meaning |
|--------|---------|
| 200 | Success (`GET`, `PUT`, `PATCH`) |
| 201 | Created (`POST`) |
| 204 | No Content (`DELETE`) |
| 400 | Bad Request (validation error) |
| [401](#401-unauthorized) | Unauthorized (authentication required) |
| 403 | Forbidden (insufficient permissions) |
| [404](#404-not-found) | Not Found |
| [412](#412-precondition-failed-etag-mismatch) | Precondition Failed (`ETAG` mismatch) |
| [428](#428-precondition-required) | Precondition Required (`If-Match` header missing) |
| [503](#503-service-unavailable) | Service Unavailable (API disabled) |

## 401 Unauthorized

If credentials are invalid or authentication is not configured, the API returns a `401 Unauthorized` error. To resolve the error:

1. Test the credentials against the service:

    ```bash
    # Test with your admin credentials
    curl -k -u user:password \
      https://your-dx-host/dx/api/wcm/v3/libraries?limit=1
    ```

2. Confirm that the credentials are valid and have the necessary permissions to access the WCM content.

## 404 Not Found

A request for a library with an ID that does not exist returns a `404 Not Found` error:

```json
{
  "type": "urn:hcl:wcm:api:v3:problem:not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Library with ID '<LIBRARY_ID>' not found",
  "timestamp": "<TIMESTAMP>",
  "traceId": "<TRACE_ID>"
}
```

To resolve the error, ensure that the ID in the request matches an existing library. For more information about finding library IDs, refer to [Listing all libraries](use_wcm_rest_v3/libraries.md#listing-all-libraries).

If the WebEngine pod is not running or the API is not deployed, the API Explorer displays a `404 Not Found` error. To resolve the error:

1. Check the pod status and the startup logs:

    ```bash
    kubectl get pods -n dx | grep webengine
    kubectl logs -n dx dx-deployment-webengine-0 | grep "wcm.api.v3"
    ```

2. Confirm that the startup logs show that WCM API V3 loaded successfully.

## 412 Precondition Failed (`ETAG` mismatch)

A `PATCH` request whose `If-Match` header holds an `ETag` value that no longer matches the library returns a `412 Precondition Failed` error:

```json
{
  "type": "urn:hcl:wcm:api:v3:problem:precondition-failed",
  "title": "Precondition Failed",
  "status": 412,
  "detail": "ETag mismatch. Resource has been modified.",
  "instance": "/dx/api/wcm/v3/libraries/<LIBRARY_ID>",
  "timestamp": "<TIMESTAMP>"
}
```

To resolve the error, retrieve the library again and send the new `ETag` value in the `If-Match` header. For more information, refer to [Updating a library](use_wcm_rest_v3/libraries.md#updating-a-library).

## 428 Precondition Required

A `PATCH` request that omits the `If-Match` header returns a `428 Precondition Required` error. To resolve the error, send the `ETag` value from a previous `GET` of the library in the `If-Match` header.

## 503 Service Unavailable

If the WCM API V3 feature toggle is explicitly disabled, the API returns a `503 Service Unavailable` error. To resolve the error:

1. Check the current Helm configuration value:

    ```bash
    helm get values dx-deployment -n dx | grep wcmApiV3Enabled
    ```

2. Re-enable the feature toggle:

    ```bash
    helm upgrade dx-deployment hcl/hcl-dx-deployment \
      --set configuration.webEngine.wcmApiV3Enabled=true \
      --namespace dx
    ```

???+ info "Related information"
    - [REST service for Web Content Manager V3](index.md)
    - [Configuring WCM REST API V3](configure_wcm_rest_v3.md)
    - [Using WCM REST API V3](use_wcm_rest_v3/index.md)
