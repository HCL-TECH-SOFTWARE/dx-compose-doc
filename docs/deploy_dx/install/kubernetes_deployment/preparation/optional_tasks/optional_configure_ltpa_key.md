# Configuring LTPA

Lightweight Third Party Authentication (LTPA) enables Single Sign-On (SSO) for WebEngine. On Kubernetes, you can configure LTPA in three ways:

- Automatic provisioning: The default method for generating the key and password pair when Helm hooks and Kubernetes API lookups are available.
- Custom Secret (`customLtpaSecret`): The method for creating your own key and password pair and referencing its Secret in the Helm values.
- Shared configuration: The method for using LTPA keys from a shared configuration. To consume LTPA keys from shared configuration, refer to [Enabling and configuring Configuration Sharing](../../../../../getting_started/integration/config_sharing.md#enabling-and-configuring-configuration-sharing).

!!! important
    - A configured `customLtpaSecret` or shared configuration takes precedence and bypasses automatic provisioning.
    - Share LTPA key material only among applications in the same SSO trust domain and keep independent deployments isolated.

## Provisioning LTPA automatically

Automatic provisioning is the default method when you do not configure a custom Secret or a shared configuration.

- Helm generates one key and password pair during the first install and stores it in a namespace Secret shared across all WebEngine replicas.
- Helm reuses the existing pair during restarts, upgrades, and scaling, and does not rotate keys automatically.
- Helm does not reuse built-in keys. When you migrate from those keys, existing LTPA sessions end and users must sign in again.

!!! important
    Do not roll back to an image that trusts the old built-in keys.

### Prerequisites

Automatic provisioning requires a Helm deployment that meets the following conditions:

- Helm can run hooks and access the Kubernetes API of a live cluster.
- Helm `lookup` functions are enabled, with `global.disableHelmLookupFunctions` set to `false` (default). GitOps controllers that render charts offline by using `helm template` cannot use lookups. For more information, refer to [Deploying DX Compose using GitOps](../../gitops_dx_deployment.md).

If you do not meet these requirements, set `configuration.webEngine.ltpa.autoProvision` to `false`, and configure a [custom Secret](#using-a-custom-secret) or a shared configuration. Always configure another LTPA source before you turn off automatic provisioning.

### Security requirements

!!! warning
    Any user who can create a pod with the bootstrap `ServiceAccount` can publish a different key pair before Helm does, or read the automatically provisioned credentials afterward. Setting `automountServiceAccountToken` to `false` does not prevent explicit token projection, and immutable keys block updates but not reads.

The Helm chart does not install namespace isolation or admission policies. Before using automatic provisioning in production, apply these controls or use a [custom Secret](#using-a-custom-secret) instead:

- Restrict workload creation and modification in the release namespace to trusted operators and automation.
- If other users need workload access, enforce an admission policy that:
    - Blocks using `<release>-ltpa-bootstrap` as a `ServiceAccount` and mounting the automatically provisioned LTPA Secret.
    - Blocks `exec`, ephemeral containers, and `ServiceAccount` token requests on bootstrap pods.
    - Does not authorize requests based only on pod names or labels.
- Restrict read access to Secrets and modification of the bootstrap `Role` or `RoleBinding` to trusted identities.
- Encrypt Secrets at rest and protect backups because Helm stores the keys and password together.

### Validating the security controls

To validate the controls in a non-production namespace:

1. Use an identity that represents an untrusted user.
2. Confirm that Kubernetes denies each of the following attempts:
    - Using the bootstrap `ServiceAccount`.
    - Mounting the LTPA Secret.
    - Requesting a token for the bootstrap `ServiceAccount`.
    - Accessing the bootstrap pods.
3. Confirm that the authorized provisioning `job` succeeds.
4. Trigger a failed provisioning attempt, and verify:
    - If a retry runs, it cleans up before it reruns.
    - If no retry runs, an operator can revoke the `RoleBinding`. For more information, refer to [Cleaning up temporary permissions after a failure](#cleaning-up-temporary-permissions-after-a-failure).

!!! note
    Role-Based Access Control (RBAC) checks alone do not confirm that the admission policy works.

### Cleaning up temporary permissions after a failure

The bootstrap job uses temporary, narrowly scoped permissions. After a successful run, Helm removes the temporary bootstrap resources. After a failed run, Helm cleans up the leftover job resources when it retries. If no retry runs, the chart does not guarantee cleanup.

If provisioning fails and you do not plan to retry, revoke the temporary `RoleBinding`, and then remove the `Role` and `ServiceAccount`:

```bash
kubectl delete rolebinding <release>-ltpa-bootstrap -n <namespace>
kubectl delete role <release>-ltpa-bootstrap -n <namespace>
kubectl delete serviceaccount <release>-ltpa-bootstrap -n <namespace>
```

- `<release>`: The Helm release name.
- `<namespace>`: The namespace of the WebEngine release.

!!! note
    - Do not delete the `<release>-webengine-ltpa` Secret or its `<secret>-state` ConfigMap during cleanup. Both remain after you uninstall the release. Back them up.
    - If you lose the credentials or state, or they become inconsistent, provisioning fails and Helm does not generate a replacement. Restore the original pair as a custom Secret, and reference it by using `customLtpaSecret`. Do not delete the state ConfigMap to force regeneration.
    - Restrict access to Secrets and backups, and encrypt Secrets at rest. Storing the key and password in the same Secret does not create separate security boundaries.

## Using a custom Secret

Use a custom Secret if you want to manage your own LTPA key and password pair, or if you cannot enforce the security controls required for automatic provisioning. To prevent Helm from creating the bootstrap identity, set `configuration.webEngine.ltpa.customLtpaSecret` to the name of your Secret and set `configuration.webEngine.ltpa.autoProvision` to `false`.

The Secret must contain nonempty `ltpa.keys` and `password` entries. WebEngine does not support inline LTPA keys. Do not put passwords or key material in Helm values or images.

### Prerequisites

Before you start, complete the following tasks:

- Obtain `kubectl` access to the WebEngine release namespace.
- Install `openssl` to generate the password.
- Prepare a compatible Liberty installation or a running WebEngine pod to create the key file.

To create and reference a custom Secret:

1. Create a protected directory and generate the password. The command writes the password file without a trailing newline.

    ```bash
    set -euo pipefail
    umask 077
    NAMESPACE='<namespace>'
    LTPA_DIR="$(mktemp -d)"
    LTPA_PASSWORD="$(openssl rand -hex 32)"
    printf '%s' "$LTPA_PASSWORD" > "$LTPA_DIR/password"
    ```

    `<namespace>`: The namespace of the WebEngine release.

2. Generate the LTPA key file by using one of the following methods. Use only one method so that every replica receives the same key pair. Because `securityUtility` receives the password as a command-line argument, keep shell tracing disabled, and do not expose process arguments or logs.

    === "Using a compatible Liberty installation"

        ```bash
        WLP_HOME='/path/to/wlp'
        "$WLP_HOME/bin/securityUtility" createLTPAKeys \
          --password="$LTPA_PASSWORD" \
          --file="$LTPA_DIR/ltpa.keys"
        ```

        `'/path/to/wlp'`: The installation directory of the compatible Liberty installation.

    === "Using a running WebEngine pod"

        This method writes `ltpa.keys` directly to your local directory without printing the key contents to the terminal.

        ```bash
        RELEASE='<release>'
        POD="${RELEASE}-web-engine-0"
        POD_KEY_FILE="/tmp/ltpa-keys-$$.xml"
        kubectl exec -n "$NAMESPACE" "$POD" -- \
          /opt/openliberty/wlp/bin/securityUtility createLTPAKeys \
          --password="$LTPA_PASSWORD" \
          --file="$POD_KEY_FILE"

        kubectl exec -n "$NAMESPACE" "$POD" -- \
          cat "$POD_KEY_FILE" > "$LTPA_DIR/ltpa.keys"
        kubectl exec -n "$NAMESPACE" "$POD" -- rm -f "$POD_KEY_FILE"
        ```

        `'<release>'`: The Helm release name.

3. Create the Secret. If key generation or copying failed, do not create the Secret.

    ```bash
    unset LTPA_PASSWORD

    kubectl create secret generic webengine-ltpa-v2 \
      --from-file=ltpa.keys="$LTPA_DIR/ltpa.keys" \
      --from-file=password="$LTPA_DIR/password" \
      -n "$NAMESPACE"
    ```

    `webengine-ltpa-v2`: The name of the new Secret. Use a different name for each rotation.

4. Reference the Secret in the Helm values.

    ```yaml
    configuration:
      webEngine:
        ltpa:
          customLtpaSecret: "webengine-ltpa-v2"
    ```

5. Apply the Helm values by installing or upgrading the release. For more information, refer to [Installing DX Compose](../../install.md) or [Upgrading Helm deployment](../../update_helm_deployment.md).

Keep the `ltpa.keys` and `password` files in protected storage. Do not print them, commit them, or include them in build contexts. Kubernetes encodes Secret data in Base64 but does not encrypt it, so restrict access to the Secret and its backups.

## Rotating keys

### Prerequisites

Before you rotate the LTPA keys:

- Back up the current LTPA credentials.
- Identify every SSO participant that uses the current keys.
- Plan a coordinated rollout. A temporary key mismatch between participants can interrupt SSO.

To rotate LTPA keys:

1. Generate new signing keys and create a versioned Secret. For the steps, refer to [Using a custom Secret](#using-a-custom-secret). Changing only the password does not retire the old keys.
2. Update your Helm values by setting `configuration.webEngine.ltpa.customLtpaSecret` to the name of the new versioned Secret.
3. Configure each participant to use the new keys and remove any obsolete `validationKeys` entries or overrides that still trust retired keys.
4. Apply the Helm upgrade. For more information, refer to [Upgrading Helm deployment](../../update_helm_deployment.md).
5. Restart pods if needed. If updating the Secret data does not trigger a pod rollout, restart WebEngine and all SSO participants to load the new key pair. To restart WebEngine, run the following command:

    ```bash
    kubectl rollout restart statefulset/<release>-web-engine -n <namespace>
    ```

    - `<release>`: The Helm release name.
    - `<namespace>`: The namespace of the WebEngine release.

    For other SSO participants, use the restart method of each product.

6. Monitor the WebEngine rollout. Run the following command:

    ```bash
    kubectl rollout status statefulset/<release>-web-engine -n <namespace>
    ```

7. Confirm that new sign-ins succeed and that all SSO participants reject old LTPA cookies.
8. Delete the previous LTPA Secrets only after you complete verification.

## Troubleshooting

WebEngine startup fails if the configured LTPA Secret is missing, malformed, unreadable, or incomplete. The deployment does not generate replacement keys. To resolve this issue:

1. Check that the custom Secret contains nonempty `ltpa.keys` and `password` data keys. To list the data key names without displaying their values, run the following command:

    ```bash
    kubectl describe secret <secret-name> -n <namespace>
    ```

    - `<secret-name>`: The name of the custom LTPA Secret.
    - `<namespace>`: The namespace of the WebEngine release.

2. If the Secret is incorrect, create a Secret with a new name by following the steps in [Using a custom Secret](#using-a-custom-secret).
3. Update `customLtpaSecret` and roll out WebEngine again.

To recover a lost or inconsistent automatically provisioned Secret, refer to [Cleaning up temporary permissions after a failure](#cleaning-up-temporary-permissions-after-a-failure).