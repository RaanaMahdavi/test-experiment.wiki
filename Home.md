Yes — forget the multiline and base64 approach.

Use **one-line valid TOML** instead. This should work because it still creates the same `auth` object that Streamlit needs.

Paste this as the **single Key Vault secret value**:

```toml
auth = { redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback", cookie_secret = "YOUR_LONG_COOKIE_SECRET", client_id = "YOUR_SSO_CLIENT_ID", client_secret = "YOUR_SSO_CLIENT_SECRET", server_metadata_url = "https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0/.well-known/openid-configuration" }
```

This is valid TOML in one line.

So instead of this multiline version:

```toml
[auth]
redirect_uri = "..."
cookie_secret = "..."
```

you use the inline-table version:

```toml
auth = { redirect_uri = "...", cookie_secret = "...", client_id = "...", client_secret = "...", server_metadata_url = "..." }
```

Both represent the same structure:

```python
auth.redirect_uri
auth.cookie_secret
auth.client_id
auth.client_secret
auth.server_metadata_url
```

## In Key Vault

Create one secret:

```text
streamlit-secrets-toml
```

Secret value:

```toml
auth = { redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback", cookie_secret = "YOUR_LONG_COOKIE_SECRET", client_id = "YOUR_SSO_CLIENT_ID", client_secret = "YOUR_SSO_CLIENT_SECRET", server_metadata_url = "https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0/.well-known/openid-configuration" }
```

## ExternalSecret

Then use the simple ExternalSecret, no decoding:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: streamlit-auth-secrets
  namespace: procurement-app
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-kv
    kind: SecretStore
  target:
    name: streamlit-auth-secrets
    creationPolicy: Owner
  data:
    - secretKey: secrets.toml
      remoteRef:
        key: streamlit-secrets-toml
```

## Mount it

In your Helm values:

```yaml
volumes:
  - name: streamlit-auth-secrets
    secret:
      secretName: streamlit-auth-secrets

volumeMounts:
  - name: streamlit-auth-secrets
    mountPath: /app/.streamlit/secrets.toml
    subPath: secrets.toml
    readOnly: true
```

So the answer is: **yes, you can keep everything in one Key Vault secret and paste it as one line**, but use this format:

```toml
auth = { ... }
```

not:

```toml
[auth] redirect_uri = ...
```
