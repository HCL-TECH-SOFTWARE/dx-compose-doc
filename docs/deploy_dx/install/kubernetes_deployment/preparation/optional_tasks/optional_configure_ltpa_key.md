# Configuring LTPA

Lightweight Third Party Authentication (LTPA) enables Single Sign-On (SSO) for WebEngine. Kubernetes deployments can use automatic Helm provisioning, supply a deployment-specific LTPA Secret, or consume exactly one intentionally shared Leap LTPA configuration. Independent deployments must not share keys. Replicas and applications in an intentional SSO trust domain must share the same keys.

## Automatic Helm provisioning

Automatic provisioning is enabled by default for Helm deployments with live Kubernetes API access and without an existing custom Secret or intentional Leap sharing. It supports both single-replica and scaled, multi-replica WebEngine deployments. A fresh installation needs no additional LTPA values; the default is:

```yaml
configuration:
  webEngine:
    ltpa:
      autoProvision: true
```

On first install, Helm creates a fixed-name empty `Opaque` Secret and pending state ConfigMap if they do not already exist. A pre-install or pre-upgrade Job uses the WebEngine image to generate a new random key/password pair and initializes the named objects with resource-version-conditional updates, then makes their contents immutable. The same automatic first-time provisioning applies when migrating from image-baked keys; those keys are never imported or reused. The chart checks retained state and prior StatefulSet evidence before allowing fresh initialization, and fails closed if credentials from a previously managed deployment are missing. One pair is provisioned per Helm release, not per pod: every WebEngine replica references the same Secret, including replicas added during scale-out. The generator reads its password through a private file rather than OS process arguments. There is no local Docker or Java requirement, although the cluster might need to pull the image. Live API access means Helm and the bootstrap Job can contact the Kubernetes API; internet access is not required if the images are available within the environment. Subsequent Jobs validate and reuse existing managed keys; ordinary upgrades, restarts and scaling never rotate them. Existing `customLtpaSecret` and Leap sources take precedence and disable the bootstrap Job.

The first migration from image-baked keys automatically creates a new deployment-specific pair and invalidates existing LTPA sessions, so users must log in again. No migration toggle is required. Preserve configured customer Secrets and intentional Leap sharing; they take precedence over managed generation.

Existing `customLtpaSecret` and intentional Leap sharing take precedence even when automatic provisioning is enabled. Restricted/offline deployments can set `configuration.webEngine.ltpa.autoProvision: false`, but must supply an existing source; disabling automatic provisioning without another source fails deployment. `autoProvision` is the only customer-facing provisioning switch.

Helm must execute hooks and have permission to create the named empty storage, bootstrap ServiceAccount, Role and RoleBinding. The Job receives only `get` and `update` permissions on its exact Secret and state ConfigMap names. It cannot create arbitrary objects, delete or list resources, or administer RBAC. Kubernetes does not permit changing the pre-created Secret's `Opaque` type through an update; it cannot become a service-account-token Secret. Existing key data is immutable and never overwritten. WebEngine receives no new API permissions. The bootstrap needs Kubernetes API connectivity and pre-existing registry credentials configured in `images.imagePullSecrets`; it cannot use image-pull resources created later by the main release. Managed provisioning requires online Helm lookups. Offline rendering, GitOps and hook-disabled workflows must use an external Secret. Automatic provisioning cannot be combined with `incubator.enableConfigurationSharing`; use an external Secret for cross-application SSO.

### Temporary permissions and failure cleanup

Provisioning uses its own temporary service account, independently of WebEngine and RTC. No pod receives permission to administer RBAC. Successful hooks remove the temporary Job and bootstrap RBAC resources. If a Job fails, its hook deletion policy removes the Job; the ServiceAccount, Role and RoleBinding are removed before a retry. If no retry will be made, an authorized operator must revoke the RoleBinding first, then remove only this release's temporary bootstrap resources from the release namespace:

```bash
kubectl delete rolebinding <release>-ltpa-bootstrap -n <namespace>
kubectl delete role <release>-ltpa-bootstrap -n <namespace>
kubectl delete serviceaccount <release>-ltpa-bootstrap -n <namespace>
```

Do not delete the retained LTPA Secret or its state ConfigMap during cleanup. GitOps deployment runners must execute Helm hooks and provide equivalent cleanup after failure, or use an external Secret.

Production RBAC and admission policies must restrict who may create workloads, select service accounts and mount Secrets. Arbitrary pod-creation permission can let another workload use the bootstrap identity or mount keys directly. Exact-name permissions and immutable keys do not prevent credential reads or injection of a different valid pair during pending initialization. Before enabling automatic provisioning, apply and validate the [Kubernetes LTPA hardening controls](../../../../manage/cfg_webengine/configuration_changes_using_overrides.md#kubernetes-controls-for-automatic-ltpa-provisioning). These namespace-wide restrictions are customer cluster policy; the chart does not revoke developers' permissions or introduce admission controllers.

Protect and back up the generated `<release>-webengine-ltpa` Secret and preserve its `<secret>-state` ConfigMap; long names are truncated. These resources have no Job owner reference and are retained across cleanup, rollback and uninstall. Helm records only the empty storage manifests, never generated keys or passwords. An interruption during initial provisioning can be retried while the owned pending state and Secret are retained; published keys are reused rather than replaced. Missing, invalid, unowned or identity-mismatched material fails closed. To recover lost keys, restore the backed-up pair into a new external Secret and configure `customLtpaSecret`; do not delete the state record to force regeneration. Automatic rotation is not provided. The Secret contains both keys and password, so protect access, encryption at rest and backups; the password is not a separate security boundary. Do not roll back to images that trust the old image-baked keys.

## Configuration method

For customer-supplied LTPA credentials, reference an existing Kubernetes Secret. The default Helm-managed provisioning does not require a custom Secret. Specify the following property when using a customer Secret:

```yaml
configuration:
  webEngine:
    ltpa:
      customLtpaSecret: "my-webengine-ltpa-secret"
```

!!!note
    WebEngine does not support inline LTPA key values. Never put passwords or key material in Helm values or images.

WebEngine application containers do not generate or reuse image-embedded LTPA keys. With automatic provisioning, the dedicated Helm Job prepares the Secret before application startup. Otherwise, provision the external Secret before installing or upgrading WebEngine.

## Provisioning LTPA Keys

Automatic Helm provisioning does not require these manual steps. To supply your own pair, use `securityUtility` from either a compatible Liberty installation or a running WebEngine pod. Use one generator only so all replicas receive the same pair. Generating from a pod requires an already-running WebEngine; for a fresh installation, automatic provisioning is the simplest option.

```bash
set -euo pipefail
umask 077
PROVISIONED_DIR="$(mktemp -d)"
LTPA_PASSWORD="$(openssl rand -hex 32)"
printf '%s' "$LTPA_PASSWORD" > "$PROVISIONED_DIR/password"
```

Choose one generation method:

```bash
# Option 1: a compatible Liberty installation
WLP_HOME='/path/to/wlp'
"$WLP_HOME/bin/securityUtility" createLTPAKeys \
  --password="$LTPA_PASSWORD" \
  --file="$PROVISIONED_DIR/ltpa.keys"
```

```bash
# Option 2: one running WebEngine pod
NAMESPACE='<namespace>'
RELEASE='<release>'
POD="${RELEASE}-web-engine-0"
POD_KEY_FILE="/tmp/ltpa-keys-$$.xml"
kubectl exec -n "$NAMESPACE" "$POD" -- \
  /opt/openliberty/wlp/bin/securityUtility createLTPAKeys \
  --password="$LTPA_PASSWORD" \
  --file="$POD_KEY_FILE"

kubectl exec -n "$NAMESPACE" "$POD" -- \
  cat "$POD_KEY_FILE" > "$PROVISIONED_DIR/ltpa.keys"
kubectl exec -n "$NAMESPACE" "$POD" -- rm -f "$POD_KEY_FILE"
unset LTPA_PASSWORD
```

The password file contains no trailing newline. `securityUtility` receives the password as a command-line argument; keep shell tracing disabled and do not expose process arguments or logs. The pod option copies the generated key file directly to the protected local directory without printing it. Keep both files together in protected storage; do not print, commit, or include them in build contexts. If key generation or copying fails, do not create a Secret from that directory.

### Creating a Custom LTPA Secret for WebEngine

When using a custom LTPA Secret, it must contain the WebEngine data keys below:

| Key | Description | Format |
|-----|-------------|--------|
| `ltpa.keys` | LTPA keys file content | Secret data containing the generated key file |
| `password` | Password for LTPA keys | Secret data containing a random password |

- To create a custom Secret using `kubectl`, run the following command:

    ```bash
    kubectl create secret generic webengine-ltpa-v1 \
      --from-file=ltpa.keys="$PROVISIONED_DIR/ltpa.keys" \
      --from-file=password="$PROVISIONED_DIR/password" \
      -n <your-namespace>
    ```

Use a new versioned Secret name for each rotation. Kubernetes Secret data is not encrypted merely because it is Base64-encoded: restrict Secret RBAC, enable appropriate encryption at rest, and protect backups.

## Configuration examples

The following examples demonstrate how to configure LTPA for different environments:

- **Configure WebEngine with its own LTPA keys**

    1. Create the Kubernetes Secret in your target namespace using an existing key file before you deploy:

        ```bash
        kubectl create secret generic webengine-ltpa-v1 \
          --from-file=ltpa.keys="$PROVISIONED_DIR/ltpa.keys" \
          --from-file=password="$PROVISIONED_DIR/password" \
          -n production
        ```

    2. Reference the created Secret in your `values.yaml` file:

        ```yaml
        applications:
          webEngine: true
          core: false

        configuration:
          webEngine:
            ltpa:
              customLtpaSecret: "webengine-ltpa-v1"
        ```

- **Configure cross-application SSO**

    Core and WebEngine use different LTPA Secret formats. Do not point both applications at the same Secret unless a supported integration format has been explicitly provisioned for both runtimes. The WebEngine Secret must contain `ltpa.keys` and `password`; the Core Secret uses Core's six-field format. Coordinate key import, rollout, and retirement across all trusting participants when enabling SSO.

## Offline rendering and GitOps

With `global.disableHelmLookupFunctions: true`, Helm cannot inspect Secret contents. Prefer a new versioned Secret name for each rotation and update `configuration.webEngine.ltpa.customLtpaSecret`; the changed reference updates the pod checksum. If the Secret name or shared-source configuration remains unchanged, explicitly recreate WebEngine pods after distributing the new keys, using `kubectl rollout restart statefulset/<release>-web-engine -n <namespace>` or your deployment automation's equivalent. Secret contents are validated at startup, not during offline rendering.

With lookups enabled, the chart verifies that the Secret exists and has both required fields; its contents participate in the checksum during a Helm upgrade. There is no background Secret watcher.

## Intentional shared configuration

To consume Leap keys, leave `customLtpaSecret` empty and configure one `incubator.consumeSharedConfigs` entry named `leap-shared-config`. Exactly one version in its configured range must exist and contain `ltpa.keys` and `ltpa.keys.password`. Do not configure direct and shared LTPA sources together. Missing, incomplete, or multiple sources stop startup without replacing any keys.

When WebEngine exports `dx-shared-config-v1`, upgrading the producer refreshes that copy only when Helm lookups are enabled. Coordinate updates and pod recreation for every consumer; updating the producer Secret alone is insufficient. Lookup-disabled deployments must arrange shared-Secret distribution explicitly.

## Upgrade and rotation

1. Back up the current deployment configuration securely and identify every SSO participant. Existing intentional customer keys are not automatically replaced.
2. For deployments using automatic provisioning, the first migration from image-embedded keys generates a genuinely new pair automatically; existing sessions are invalidated and users must log in again. For customer-managed provisioning, use the steps above to generate genuinely new signing keys and a random password; changing only the password does not retire the old signing keys.
3. If using customer-managed provisioning or rotating keys, provision a new versioned Secret before the image/chart upgrade and update every participant to use the new pair. Remove obsolete `validationKeys` entries and customer overrides that continue trusting old keys.
4. Run the Helm upgrade with the new Secret reference. For offline rendering with an unchanged Secret reference or shared-source configuration, explicitly recreate WebEngine pods after updating the Secret. Wait for `kubectl rollout status statefulset/<release>-web-engine -n <namespace>` and recreate all other SSO consumers' pods as appropriate.
5. Verify that new logins work across intended participants and old cookies are rejected everywhere. Only then retire old Secrets and protected copies according to your retention policy. Do not restore image-embedded keys as a rollback shortcut.

Secret environment variables and `subPath` mounts are fixed for the lifetime of a pod. A JVM-only restart does not refresh them. Plan for session invalidation and a coordinated maintenance window: a rolling update can temporarily contain participants with different keys.

## Troubleshooting

**LTPA provisioning failure**

Startup rejects missing, malformed, unreadable, mismatched, or conflicting LTPA inputs before starting Liberty. It does not repair inputs by creating replacement keys. Verify the pair in protected storage, without printing its contents, and provision a corrected versioned Secret.

**LTPA keys file not found error**

Deploying WebEngine with a Secret that is missing the required ltpa.keys data key results in a pod failure.

To resolve this, verify the Secret configuration and recreate it if necessary:

1. Verify the Secret exists:

    ```bash
    kubectl get secret my-webengine-ltpa-secret -n <namespace>
    ```

2. Verify the key name in the Secret data:

    ```bash
    kubectl describe secret my-webengine-ltpa-secret -n <namespace>
    ```

3. If the key is missing or incorrect, create a corrected Secret under a new name and update the release:

    ```bash
    kubectl create secret generic webengine-ltpa-v2 \
      --from-file=ltpa.keys="$PROVISIONED_DIR/ltpa.keys" \
      --from-file=password="$PROVISIONED_DIR/password" \
      -n <namespace>
    ```
