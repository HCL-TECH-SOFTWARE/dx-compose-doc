# Configuring LTPA

Lightweight Third Party Authentication (LTPA) enables Single Sign-On (SSO) for WebEngine. For Kubernetes, use automatic provisioning, provide a custom LTPA Secret, or consume LTPA keys from a shared configuration. Share key material only among applications in the same SSO trust domain; keep independent deployments separate.

## Automatic provisioning

Automatic provisioning is enabled by default for Helm installations that can run hooks and access the Kubernetes API. When no custom Secret or shared configuration is configured, the first install creates one deployment-specific key/password pair in a namespaced Secret. Every WebEngine replica uses the same pair. Image-baked keys are never reused. The first migration from image-baked keys invalidates existing LTPA sessions, so users must log in again. Restarts, upgrades, and scaling reuse the pair; automatic rotation is not provided. A configured `customLtpaSecret` or shared LTPA source takes precedence and bypasses managed provisioning. Do not roll back to an image that trusts the old image-baked keys.

Managed provisioning requires Helm hooks and lookups. If these are unavailable, set `configuration.webEngine.ltpa.autoProvision: false` and configure a custom LTPA Secret or shared configuration. Do not disable automatic provisioning without configuring another source.

The bootstrap Job uses temporary, narrowly scoped Kubernetes permissions. Restrict who can create workloads, select ServiceAccounts, or mount Secrets; see the [Kubernetes LTPA hardening controls](../../../../manage/cfg_webengine/configuration_changes_using_overrides.md#kubernetes-controls-for-automatic-ltpa-provisioning). Successful hooks remove temporary resources, and a retry cleans up resources left by a failed Job.

### Temporary permissions and failure cleanup

If provisioning fails and no retry is planned, revoke the temporary RoleBinding, then remove the Role and ServiceAccount:

```bash
kubectl delete rolebinding <release>-ltpa-bootstrap -n <namespace>
kubectl delete role <release>-ltpa-bootstrap -n <namespace>
kubectl delete serviceaccount <release>-ltpa-bootstrap -n <namespace>
```

Do not delete the retained LTPA Secret or its state ConfigMap during cleanup.

Back up the generated `<release>-webengine-ltpa` Secret and its companion `<secret>-state` ConfigMap; they are retained after uninstall. If credentials or state are lost or inconsistent, provisioning fails closed rather than replacing the pair. Restore the original pair as an external Secret and reference it with `customLtpaSecret`; do not delete the state ConfigMap to force regeneration. Protect Secret access, backups, and encryption at rest. The key and password stored together are not separate security boundaries.

## Use an external Secret

For a custom LTPA Secret, create a Kubernetes Secret in the WebEngine release namespace before installing or upgrading. It must contain nonempty `ltpa.keys` and `password` entries. Reference it in Helm values:

```yaml
configuration:
  webEngine:
    ltpa:
      customLtpaSecret: "webengine-ltpa-v2"
```

WebEngine does not support inline LTPA keys. Never put passwords or key material in Helm values or images.

## Provision a custom key pair

Automatic provisioning does not require these steps. To supply your own pair, use `securityUtility` from either a compatible Liberty installation or one running WebEngine pod. Use one generator so all replicas receive the same pair. Generating from a pod requires an already-running WebEngine; automatic provisioning is simpler for a fresh installation.

```bash
set -euo pipefail
umask 077
NAMESPACE='<namespace>'
LTPA_DIR="$(mktemp -d)"
LTPA_PASSWORD="$(openssl rand -hex 32)"
printf '%s' "$LTPA_PASSWORD" > "$LTPA_DIR/password"
```

Choose one generation method:

```bash
# Option 1: a compatible Liberty installation
WLP_HOME='/path/to/wlp'
"$WLP_HOME/bin/securityUtility" createLTPAKeys \
  --password="$LTPA_PASSWORD" \
  --file="$LTPA_DIR/ltpa.keys"
```

```bash
# Option 2: one running WebEngine pod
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

```bash
unset LTPA_PASSWORD

kubectl create secret generic webengine-ltpa-v2 \
  --from-file=ltpa.keys="$LTPA_DIR/ltpa.keys" \
  --from-file=password="$LTPA_DIR/password" \
  -n "$NAMESPACE"
```

The password file has no trailing newline. `securityUtility` receives the password as a command-line argument; keep shell tracing disabled and do not expose process arguments or logs. The pod method copies the key file directly to the protected local directory without printing it. Keep both files in protected storage; do not print, commit, or include them in build contexts. If generation or copying fails, do not create the Secret. Use a new Secret name for each rotation. Kubernetes Secret data is Base64-encoded, not encrypted; restrict access and protect backups.

## Upgrade and rotation

1. Back up the current credentials and identify every SSO participant.
2. For a planned rotation, generate new signing keys; changing only the password does not retire the old keys. Create a new versioned Secret and update all participants. Remove obsolete `validationKeys` entries or overrides that continue trusting retired keys.
3. Apply the Helm upgrade. If updating Secret data does not trigger a pod rollout, restart WebEngine and all SSO consumers so they load the new pair. Wait for `kubectl rollout status statefulset/<release>-web-engine -n <namespace>`.
4. Verify that new logins work and old cookies are rejected across all participants. Retire old Secrets only after verification. Plan a coordinated rollout because a temporary mismatch in keys can interrupt SSO.

## Troubleshooting

Startup fails if the configured LTPA Secret is missing, malformed, unreadable, or incomplete; it does not generate replacement keys. Check that a custom Secret contains nonempty `ltpa.keys` and `password` data keys.

To inspect Secret data key names without displaying their values:

```bash
kubectl describe secret <secret-name> -n <namespace>
```

If the Secret is incorrect, create a corrected Secret under a new name using the commands above, update `customLtpaSecret`, and roll out WebEngine again.
