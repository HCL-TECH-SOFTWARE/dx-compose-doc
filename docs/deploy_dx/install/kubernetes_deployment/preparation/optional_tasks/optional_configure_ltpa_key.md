# Configuring LTPA

Lightweight Third Party Authentication (LTPA) enables Single Sign-On (SSO) for WebEngine. Kubernetes deployments must provision a deployment-specific LTPA Secret, or consume exactly one intentionally shared Leap LTPA configuration, before installing or upgrading WebEngine. Independent deployments must not share keys. Replicas and applications in an intentional SSO trust domain must share the same keys.

## Configuration method

To configure LTPA in WebEngine, you need to reference an existing Kubernetes Secret containing LTPA credentials. Specify the following properties:

```yaml
configuration:
  webEngine:
    ltpa:
      customLtpaSecret: "my-webengine-ltpa-secret"
```

!!!note
    WebEngine does not support inline LTPA key values. Never put passwords or key material in Helm values or images.

WebEngine containers do not generate or reuse image-embedded LTPA keys. Kubernetes deployments must provision the Secret before installing or upgrading WebEngine. Direct local Liberty starts use the repository's runtime preparation target to generate local development material.

## Provisioning LTPA Keys

Generate the key file and a cryptographically random password outside the running deployment. Do not generate keys during image builds, inside a disposable pod, or by printing key material to a terminal. Store both values in a deployment-specific Secret before installing or upgrading WebEngine.

For Kubernetes, use a trusted workstation with Docker, `kubectl`, and the fixed WebEngine release image. This example uses a new private directory every time and does not touch existing deployment keys. The container runs only the provisioning command, without network access or the WebEngine entrypoint:

```bash
set -euo pipefail
umask 077
WEBENGINE_IMAGE='<fixed-webengine-image>'
PROVISIONED_DIR="$(mktemp -d "$PWD/ltpa-provisioned.XXXXXX")"
docker run --rm --platform linux/amd64 --network none --user 0:0 \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add FOWNER \
  --security-opt no-new-privileges \
  --volume "$PROVISIONED_DIR:/keys" \
  --entrypoint /bin/bash "$WEBENGINE_IMAGE" -euc '
    umask 077
    password="$(openssl rand -hex 32)"
    printf "%s" "$password" > /keys/password
    if ! /opt/openliberty/wlp/bin/securityUtility createLTPAKeys \
        --password="$password" --file=/keys/ltpa.keys >/dev/null 2>&1; then
      echo "LTPA generation failed; do not use this directory." >&2
      exit 1
    fi
    if ! LTPA_PASSWORD="$password" java --class-path "/opt/openliberty/wlp/lib/*" \
        /opt/openliberty/wlp/usr/svrcfg/scripts/ValidateLTPA.java /keys/ltpa.keys >/dev/null 2>&1; then
      echo "LTPA validation failed; do not use this directory." >&2
      exit 1
    fi
    chown "$1:$2" /keys /keys/ltpa.keys /keys/password
    chmod 700 /keys
    chmod 600 /keys/ltpa.keys /keys/password
  ' provision-ltpa "$(id -u)" "$(id -g)"
```

Keep both files together in protected storage. The password file contains no trailing newline. The random hexadecimal password avoids command-line parsing ambiguities with special characters. Do not print, commit, or include these files in build contexts. If any command fails, do not create a Secret from that directory.

### Creating a Custom LTPA Secret for WebEngine

When using a custom LTPA Secret, the Secret must contain exactly the WebEngine data keys below:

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
2. For deployments that used image-embedded keys, generate genuinely new signing keys and a random password using a fixed image. Changing only the password does not retire the old signing keys.
3. Provision a new versioned Secret before the image/chart upgrade. Update every participant to use the new pair. Remove obsolete `validationKeys` entries and customer overrides that continue trusting old keys.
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
