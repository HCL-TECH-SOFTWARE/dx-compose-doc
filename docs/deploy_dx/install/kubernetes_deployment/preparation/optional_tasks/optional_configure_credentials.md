# Configure Credentials

HCL Digital Experience (DX) Compose 9.5 uses several credentials in its deployment to manage access between applications and from outside the container deployment.

## Randomized passwords

Upon initial deployment, passwords in HCL DX Compose 9.5 are randomized and stored in secrets. Retrieve the randomized credentials using the following commands:

To get the credentials for HCL DX WebEngine administrative access, use:

```bash
kubectl get secret <release-name>-web-engine-wps --namespace <namespace> -o=jsonpath="{.data.username}" | base64 --decode && echo
kubectl get secret <release-name>-web-engine-wps --namespace <namespace> -o=jsonpath="{.data.password}" | base64 --decode && echo
```

## Adjusting default credentials

You can adjust the default credentials that HCL DX Compose 9.5 is using by adding the following syntax and updating the values to your `custom-values.yaml` file. For details about the custom secrets, refer to [Configuring Credentials from Secrets](#configuring-credentials-from-secrets).

```yaml
# Security related configuration, e.g. default credentials
security:
  # Security configuration for WebEngine
  webEngine:
    # Credentials used for HCL DX WebEngine administrative access.
    # The credentials defined in these values define the HCL DX WebEngine administrative user. The user gets created if necessary and/or the password is set to the current value.
    # Admin user for WebEngine, can not be adjusted currently.
    webEngineUser: "wpsadmin"
    webEnginePassword: ""

  # Security configuration for Open LDAP
  openLdap:
    # Admin user for Open LDAP, can not be adjusted currently.
    ldapUser: "REDACTED"
    # Admin password for Open LDAP
    ldapPassword: "REDACTED"
```

## DAM PostgreSQL usernames

Digital Asset Management (DAM) usernames must meet the following requirements:

- Start with a lowercase letter (`a` to `z`) or an underscore (`_`).
- Contain only lowercase letters (`a` to `z`), digits (`0` to `9`), underscores (`_`), dollar signs (`$`), at signs (`@`), hyphens (`-`), asterisks (`*`), or periods (`.`).
- Contain a maximum length of 63 characters.
- Do not begin with `pg_`.
- Do not use the reserved names `public` or `none`.
- Do not use uppercase letters, spaces or characters others than those listed in these requirements.
- Do not include double quotation marks as part of the username value.

Configure the usernames under `security.digitalAssetManagement` in your Helm values:

```yaml
security:
  digitalAssetManagement:
    dbUser: 'db-user@example.com'
    damUser: 'dam-user@example.com'
    replicationUser: 'rep_user-1'
```

- `dbUser: 'db-user@example.com'`: The username DAM uses to access the persistence database (corresponds to `customDBSecret`).
- `damUser: 'dam-user@example.com'`: The username for the DAM persistence user (corresponds to `customDamSecret`).
- `replicationUser: 'rep_user-1'`: The username used for replication between database nodes (corresponds to `customReplicationSecret`).

To define the usernames in custom secrets instead of Helm values, refer to [Configuring Credentials from Secrets](#configuring-credentials-from-secrets). If you use a custom secret, the corresponding Helm value can be empty but the `username` value must meet these requirements.

## Updating credentials

If the user credentials were changed manually and not through the Helm values, you must update the values for WebEngine credentials in Helm. Refer to [Adjusting default credentials](#adjusting-default-credentials) for reference. If you are using the [custom secret](#guidelines-for-configuring-credentials-from-secrets), you must also set the credentials in the secret to the current credentials. Then, execute a `helm upgrade` with those values. You can use the Helm values to change the credentials.

If an LDAP is configured as the user registry, you must manually set the security credentials to the credentials of the administrator user from LDAP. If the users are changed in the LDAP, you must manually update the security credentials in the Helm chart. The credentials are used in several startup and configuration scripts. Changes in the Helm values will not cause any changes to the LDAP users.

### Updating DAM database credentials

To apply the updated DAM database credentials and confirm that the changes took effect, perform the following steps:

1. Run a Helm upgrade with your updated values or custom secrets. For more information, refer to [Updating a Helm deployment](../../update_helm_deployment.md).

    ```bash
    helm upgrade -n <namespace> -f <custom-values-file> <release-name> <chart-package>
    ```

    - `<namespace>`: The Kubernetes namespace of your HCL DX Compose deployment.
    - `<custom-values-file>`: The path to your updated `custom-values.yaml` file.
    - `<release-name>`: The name of the Helm release that you used when you installed HCL DX Compose.
    - `<chart-package>`: The path to the HCL DX Compose Helm chart package that you extracted during the preparation steps (for example, `hcl-dx-deployment-vX.X.X_XXXXXXXX-XXXX.tar.gz`).

2. Load updated credentials into `Pgpool`.

    If your chart version includes credential checksums, the upgrade automatically restarts `Pgpool` to load the updated credentials and a manual restart is not required.

    For older chart versions without credential checksums, restart `Pgpool` manually by running the following command:

    ```bash
    kubectl rollout restart deployment/<pgpool-resource> -n <namespace>
    kubectl rollout status deployment/<pgpool-resource> -n <namespace>
    ```

    - `<pgpool-resource>`: The name of the Pgpool deployment (persistence-connection-pool) in your HCL DX Compose deployment.
    - `<namespace>`: The Kubernetes namespace of your HCL DX Compose deployment.

    !!!note
        The `Pgpool` rollout can briefly interrupt database connections.

3. Check the status of the DAM pod:

    ```bash
    kubectl get pod <release-name>-digital-asset-management-0 --namespace <namespace>
    ```

    - `<release-name>`: The name of your Helm release.
    - `<namespace>`: The Kubernetes namespace of your HCL DX Compose deployment.

4. Verify that the `STATUS` column shows `Running` and the `READY` column shows `1/1`.

## Upgrading credentials

Before upgrading, ensure that the current credentials are [set properly](#updating-credentials) in the Helm values.

## WebEngine security credentials

The security credentials defined in the `security` section of the Helm values are necessary to pass the user credentials to the HCL DX Compose startup scripts. The behavior slightly differs depending on the user registry that is configured for HCL DX Compose. Refer to [Registry Types](#registry-types).

## Registry Types

### LDAP

If [LDAP is configured](./optional_configure_apps.md#supported-ldap-configuration) in the Helm values under `configuration.webEngine.ldap`, the webEngine security credentials need to be manually set to the credentials of the administrator user(s) from LDAP and kept up to date manually in the helm chart if the users are changed in the LDAP. The credentials are used in several startup and configuration scripts. Changes in the helm values will not cause any changes to the LDAP users.

To learn how to manually change credentials, refer to [Updating the default administrator password](../../../../manage/cfg_webengine/update_wpsadmin_password.md).

### File-based user registry

If no LDAP is configured in the Helm values, HCL DX Compose is configured with a default file-based user repository. In this case, the security credentials for WebEngine that are specified in the `custom-values.yaml` are applied to the file-based registry. This means that any changes to the values are automatically reflected in the administrator user accounts for WebEngine and DX Compose.

| Value | Effect |
| --- | --- |
| `security.webEngine.webEngineUser` | Creates a user with this name if it does not exist already. Then makes that user the WebEngine primary admin user. |
| `security.webEngine.webEnginePassword` | Sets the password of the `webEngineUser` to this value. |

## Configuring Credentials from Secrets

You can also configure the credentials that HCL DX Compose 9.5 is using by creating a secret that contains the credentials and referencing them by adding the secret name to your `custom-values.yaml` file and doing a `helm upgrade` to apply it in the deployments:

```yaml
# Referencing the secret to configure credential, e.g. webEngine credentials
security:
  # Security configuration for webEngine
  webEngine:
    # Provide a secret name that will be used to set credentials for WebEngine
    # Required attributes:
    #   - username
    #   - password
    customWebEngineSecret: ""

```

!!! important
    Only one method of configuring credentials can be applied at once. Either configure it by using secrets or using the credentials in the Helm `custom-values.yaml`, unused credential values should be explicitly set to **empty/null**.

!!! important
    A Helm upgrade is required in order for the new credentials values to reflect inside the containers.

!!! Note
    The mechanism described above for file-based user registries applies in the same way when custom secrets are used.

### Guidelines for Configuring Credentials from Secrets

#### 1. Create a Custom Secret

Create a secret that will be used to reference credentials, this secret should contain all the required attributes (e.g. "username", "password") needed by the credentials.

There are two ways to create and deploy custom secrets:

**By Kubectl Command**\
This is the preferred way of creating a secret inside a cluster, Kubernetes will handle the encoding of the key-value pairs in a base64-encoding format. 

```console
$ kubectl create secret generic <secret-name> --from-literal=username=<your-username> --from-literal=password=<your-password> --namespace=<namespace>
```

For details please refer to the official Kubernetes documentation about [Managing Secrets using kubectl](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/).

**By YAML files**\
Secrets can also be created using a secret yaml manifest. 

!!! note
    The string values assigned in the data fields of the secret should be base64-encoded. The containers expect a base64-encoded string to be passed from the secrets key-value pairs. The credentials will not work if the values passed are plain strings.

```yaml
# Example manifest for creating secret by using a yaml file
apiVersion: "v1"
kind: "Secret"
data:
  # The value of the key-value pair should be strictly base64-encoded
  username: <username>
  # The value of the key-value pair should be strictly base64-encoded
  password: <password>
metadata:
  labels:
  name: <secret-name>
  namespace: <namespace>
type: "Opaque"
```

#### 2. Reference the Secret

Once the secret is created inside the cluster, you can now reference them in their respective custom secret fields inside the `custom-values.yaml` under `security` section. For reference, refer to this [example](./optional_configure_credentials.md#configuring-credentials-from-secrets).

!!! note
    For WebEngine Lightweight Third Party Authentication (LTPA) AND LDAP you can reference your secrets under `configuration.webEngine` section of the Helm values.

#### 3. Check the Required Attributes in Secrets

There are multiple credentials used in HCL DX Compose 9.5. Each application has different required attributes for credentials. If you want to use a secret to configure credentials for a specific application, check the data attributes of the secret that you are using. This is for the Helm chart to map and have those values passed or cascaded accordingly to each application.

!!!note
    - The username in the `Persistence DAM User Credential secret` must meet the [DAM PostgreSQL username requirements](#dam-postgresql-usernames).
    - Helm validates the inputs and does not apply the deployment if the required attributes in the custom secrets are missing or incorrect.

Here's a list of the required credential attributes for each application:

| Secrets | Helm Reference | Required Attributes | Application |
|---------|----------------|---------------------|-------------|
| WebEngine Credential secret | `security.webEngine.customWebEngineSecret` | `username`  <br> `password` | WebEngine |
| WebEngine LDAP Credential secret | `configuration.webEngine.ldap.customLdapSecret` | `bindUser` <br> `bindPassword` | WebEngine |
| [WebEngine LTPA Credential secret](./optional_configure_ltpa_key.md) | `configuration.webEngine.ltpa.customLtpaSecret` | `ltpa.version` <br> `ltpa.realm` <br> `ltpa.desKey` <br> `ltpa.privateKey` <br> `ltpa.publicKey` <br> `ltpa.password` | WebEngine |
| WebEngine Content AI Secret | `security.webEngine.customWebEngineContentAISecret` | `apiKey` | WebEngine |
| DAM Plugin Google Vision Credential secret | `security.damPluginGoogleVision.customDamGoogleVisionSecret` | `authenticationKey` <br> `apiKey` | DAM Google Vision |
| DAM Plugin Kaltura Credential secret | `security.damPluginKaltura.customDamKalturaSecret` | `authenticationKey` <br> `secretKey` | DAM Kaltura |
| Persistence Connection Pool Credential secret | `security.persistence.customConnectionPoolSecret` | `username` <br> `password` | Persistence |
| Persistence DAM User Credential secret | `security.digitalAssetManagement.customDamSecret` | `username`  <br> `password` | DAM |
| Persistence Replication Credential secret | `security.digitalAssetManagement.customReplicationSecret` | `username`  <br> `password` | DAM |
| Persistence User Credential secret | `security.digitalAssetManagement.customDBSecret` | `username`  <br> `password` | DAM |
| Image Processor Credential secret | `security.imageProcessor.customImageProcessorSecret` | `authenticationKey` | Image Processor |
| License Manager Credential secret | `security.licenseManager.customLicenseManagerSecret` | `username`  <br> `password` | License Manager |
| Open LDAP Credential secret | `security.openLdap.customLdapSecret` | `username`  <br> `password` | Open LDAP         |


**WebEngine Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-web-engine-secret
  namespace: <namespace>
type: "Opaque"
```

**WebEngine LDAP Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  bindUser: <bindUser>
  # Required attribute
  bindPassword: <bindPassword>
metadata:
  labels:
  name: sample-web-engine-ldap-secret
  namespace: <namespace>
type: "Opaque"
```

**WebEngine LTPA Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  "ltpa.version": <version>
  # Required attribute
  "ltpa.realm": <realm>
  # Required attribute
  "ltpa.desKey": <desKey>
  # Required attribute
  "ltpa.privateKey": <privateKey>
  # Required attribute
  "ltpa.publicKey": <publicKey>
  # Required attribute
  "ltpa.password": <password>
metadata:
  labels:
  name: sample-web-engine-ltpa-secret
  namespace: <namespace>
type: "Opaque"
```

**WebEngine Content AI Secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  apiKey: <apiKey>
metadata:
  labels:
  name: sample-web-engine-content-ai-secret
  namespace: <namespace>
type: "Opaque"
```

**DAM Plugin Google Vision Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  authenticationKey: <authenticationKey>
  # Required attribute
  apiKey: <apiKey>
metadata:
  labels:
  name: sample-google-vision-secret
  namespace: <namespace>
type: "Opaque"
```

**DAM Plugin Kaltura Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  authenticationKey: <authenticationKey>
  # Required attribute
  secretKey: <secretKey>
metadata:
  labels:
  name: sample-kaltura-secret
  namespace: <namespace>
type: "Opaque"
```

**Persistence Connection Pool Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-connection-pool-secret
  namespace: <namespace>
type: "Opaque"
```

**Persistence DAM User Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute. Must meet the DAM PostgreSQL username requirements.
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-dam-user-secret
  namespace: <namespace>
type: "Opaque"
```

**Persistence Replication Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-replication-secret
  namespace: <namespace>
type: "Opaque"
```

**Persistence User Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-replication-secret
  namespace: <namespace>
type: "Opaque"
```

**Image Processor Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  authenticationKey: <authenticationKey>
metadata:
  labels:
  name: sample-kaltura-secret
  namespace: <namespace>
type: "Opaque"
```

**License Manager Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-license-manager-secret
  namespace: <namespace>
type: "Opaque"
```

**Open LDAP Credential secret**

```yaml
apiVersion: "v1"
kind: "Secret"
data:
  # Required attribute
  username: <username>
  # Required attribute
  password: <password>
metadata:
  labels:
  name: sample-open-ldap-secret
  namespace: <namespace>
type: "Opaque"
```
