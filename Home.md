Yes — then use **Base64 all-in-one**. This keeps **one Key Vault secret**, but avoids the Azure Portal multiline problem.

## Step 1: Create the TOML file locally

Create a file called:

```text
streamlit-secrets.toml
```

Put this inside:

```toml
[auth]
redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback"
cookie_secret = "your-long-random-cookie-secret"
client_id = "your-sso-client-id"
client_secret = "your-sso-client-secret"
server_metadata_url = "https://login.microsoftonline.com/your-tenant-id/v2.0/.well-known/openid-configuration"
```

## Step 2: Convert it to Base64 locally

On Mac/Linux:

```bash
base64 -i streamlit-secrets.toml
```

If the output is split over multiple lines, use:

```bash
base64 -i streamlit-secrets.toml | tr -d '\n'
```

Copy the final long one-line output.

Do **not** use an online Base64 website for this because it contains secrets.

---

## Step 3: Store that one-line value in Key Vault

In Azure Portal, create/update one secret:

```text
Name: streamlit-secrets-toml-b64
Value: <paste the long base64 string>
```

Now it is okay that Azure Portal saves it as one line.

---

## Step 4: Decode it in ExternalSecret

Use this ExternalSecret:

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
    template:
      engineVersion: v2
      data:
        secrets.toml: |
          {{ .streamlit_secrets_toml_b64 | b64dec }}
  data:
    - secretKey: streamlit_secrets_toml_b64
      remoteRef:
        key: streamlit-secrets-toml-b64
```

This means:

```text
Key Vault one-line Base64 secret
→ ExternalSecret decodes it
→ Kubernetes secret contains real multiline secrets.toml
→ Streamlit can read it
```

---

## Step 5: Mount it as before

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

So yes: **you can keep all values in one Key Vault secret**, but store it as **Base64** and decode it with ExternalSecret.
