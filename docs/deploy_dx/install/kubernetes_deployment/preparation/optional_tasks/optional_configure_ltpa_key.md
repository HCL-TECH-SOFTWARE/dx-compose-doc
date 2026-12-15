# Configuring LTPA

Lightweight Third Party Authentication (LTPA) enables Single Sign-On (SSO) for WebEngine. On Kubernetes, you can configure LTPA in three ways:

- Automatic provisioning: The default method for generating the key and password pair, available when Helm hooks and Kubernetes API lookups are available.
- Custom Secret (`customLtpaSecret`): The method for creating your own key and password pair and referencing its Secret in the Helm values.
- Shared configuration: The method for using LTPA keys from a shared configuration.

!!!important
    Share LTPA key material only among applications in the same SSO trust domain and keep independent deployments isolated.

## Provisioning LTPA automatically

Helm installations that can run hooks and access the Kubernetes API enable automatic provisioning by default. When you do not configure a custom Secret or a shared configuration:

- The first installation generates one key and password pair in a namespaced Secret shared across all WebEngine replicas.
- Restarts, upgrades, and scaling reuse the existing pair. Helm does not rotate keys automatically.
- Helm never reuses image-baked keys. Migrating from image-baked keys invalidates existing LTPA sessions and requires users to log in again.
- A configured `customLtpaSecret` or shared LTPA source takes precedence and bypasses managed provisioning.

!!!important
    Do not roll back to an image that trusts the old image-baked keys.

### Managing temporary permissions and failures cleanup

Managed provisioning requires Helm hooks and lookups. If either is unavailable, set `configuration.webEngine.ltpa.autoProvision: false` and configure a custom Secret or shared configuration instead of leaving provisioning disabled without a source.

The bootstrap Job uses temporary, narrowly scoped permissions. Restrict who can create workloads, select ServiceAccounts, or mount Secrets. For more information, refer to [Kubernetes LTPA hardening controls](../../../../manage/cfg_webengine/configuration_changes_using_overrides.md#kubernetes-controls-for-automatic-ltpa-provisioning). Helm removes temporary resources after a successful run and cleans up failed Job leftovers on retry.

If provisioning fails and you do not plan to retry, revoke the temporary RoleBinding, and remove the Role and ServiceAccount:

```bash
kubectl delete rolebinding <release>-ltpa-bootstrap -n <namespace>
kubectl delete role <release>-ltpa-bootstrap -n <namespace>
kubectl delete serviceaccount <release>-ltpa-bootstrap -n <namespace>
```

- `<release>`: The Helm release name.
- `<namespace>`: The namespace of the WebEngine release.

Backup and recovery rules:

- Do not delete the retained `<release>-webengine-ltpa` Secret or its `<secret>-state` ConfigMap during cleanup. Both persist after uninstall and should be backed up.
- If credentials or state become lost or inconsistent, provisioning fails rather than regenerating a replacement. Restore the original pair as an external Secret and reference it by using `customLtpaSecret`. Do not delete the state ConfigMap to force regeneration.
- Protect access to Secrets, backups, and encryption at rest; storing the key and password together in a Secret does not create separate security boundaries.

## Using a custom Secret

For fresh deployments, automatic provisioning is simpler. Use a custom Secret when you need to supply or manage your own LTPA key and password pair.

Prerequisites:

- Create the Secret in the WebEngine release namespace before you install or upgrade.
- The Secret must contain nonempty `ltpa.keys` and `password` entries.
- WebEngine does not support inline LTPA keys. Never put passwords or key material in Helm values or images.

To create and reference a custom Secret, perform the following steps:

1. Create a protected directory and generate the password:

    ```bash
    set -euo pipefail
    umask 077
    NAMESPACE='<namespace>'
    LTPA_DIR="$(mktemp -d)"
    LTPA_PASSWORD="$(openssl rand -hex 32)"
    printf '%s' "$LTPA_PASSWORD" > "$LTPA_DIR/password"
    ```

    - `NAMESPACE='<namespace>'`: The namespace of the WebEngine release.

2. Generate the LTPA key file by using one of the following methods. Use only one method so that every replica receives the same key pair.

    **Using a compatible Liberty installation**

    ```bash
    WLP_HOME='/path/to/wlp'
    "$WLP_HOME/bin/securityUtility" createLTPAKeys \
      --password="$LTPA_PASSWORD" \
      --file="$LTPA_DIR/ltpa.keys"
    ```

    - `WLP_HOME='/path/to/wlp'`: The installation directory of the compatible Liberty installation.

    **Using a running WebEngine pod**

    This method requires a running WebEngine.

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

    - `RELEASE='<release>'`: The Helm release name.

3. Create the Secret.

    ```bash
    unset LTPA_PASSWORD

    kubectl create secret generic webengine-ltpa-v2 \
      --from-file=ltpa.keys="$LTPA_DIR/ltpa.keys" \
      --from-file=password="$LTPA_DIR/password" \
      -n "$NAMESPACE"
    ```

    - `kubectl create secret generic webengine-ltpa-v2 \`: The name of the new Secret. Use a different name for each rotation.

4. Reference the Secret in the Helm values.

    ```yaml
    configuration:
      webEngine:
        ltpa:
          customLtpaSecret: "webengine-ltpa-v2"
    ```

    - `customLtpaSecret: "webengine-ltpa-v2"`: The name of the custom LTPA Secret.

### Protecting key material

- The password file has no trailing newline.
- `securityUtility` receives the password as a command-line argument. Keep shell tracing disabled, and do not expose process arguments or logs.
- The pod method writes `ltpa.keys` directly to your local directory without printing key contents to the terminal.
- Keep `ltpa.keys` and `password` in protected storage. Do not print them, commit them, or include them in build contexts.
- If generation or copying fails, do not create the Secret.
- Kubernetes encodes Secret data in Base64 but does not encrypt it. Restrict access and protect backups.

## Upgrading and rotating keys

To upgrade or rotate the LTPA keys, perform the following steps:

1. Back up the current credentials and identify every SSO participant.
2. For a planned rotation, generate new signing keys and create a new versioned Secret. Changing only the password does not retire the old keys.
3. Update all participants. Remove obsolete `validationKeys` entries or overrides that continue to trust retired keys.
4. Apply the Helm upgrade. If updating the Secret data does not trigger a pod rollout, restart WebEngine and all SSO consumers so that they load the new pair. Wait for the rollout to finish:

    ```bash
    kubectl rollout status statefulset/<release>-web-engine -n <namespace>
    ```

    - `<release>`: The Helm release name.
    - `<namespace>`: The namespace of the WebEngine release.

5. Verify that new logins work and that all participants reject old cookies. Retire the old Secrets only after verification.

Plan a coordinated rollout, because a temporary mismatch in keys can interrupt SSO.

## Troubleshooting

WebEngine startup fails if the configured LTPA Secret is missing, malformed, unreadable, or incomplete. The deployment does not generate replacement keys. To resolve the issue, perform the following steps:

1. Check that the custom Secret contains nonempty `ltpa.keys` and `password` data keys. To list the data key names without displaying their values, run the following command:

    ```bash
    kubectl describe secret <secret-name> -n <namespace>
    ```

    - `<secret-name>`: The name of the custom LTPA Secret.
    - `<namespace>`: The namespace of the WebEngine release.

2. If the Secret is incorrect, create a corrected Secret with a new name by following the steps in [Using a custom Secret](#using-a-custom-secret). Then update `customLtpaSecret` and roll out WebEngine again.