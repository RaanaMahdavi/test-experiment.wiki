Create a **new one** for Streamlit SSO.

Do **not** update the existing `procurement-web-app-storage-secret` / `STORAGE_SECRETS` JSON for this specific purpose.

Your current secret is used by your own Python code here:

```python
storage_config = json.loads(os.environ.get("STORAGE_SECRETS", "{}"))
```

and then your app reads values like Seldon URL, Seldon scope, Azure storage connection string, tenant ID, client ID, and client secret from that JSON. 

But Streamlit login config is different. `st.login()` expects the OIDC config under Streamlit’s own `[auth]` section in `.streamlit/secrets.toml`.

So the clean structure should be:

```text
Existing secret:
procurement-web-app-storage-secret
→ STORAGE_SECRETS
→ used by your app.py for Blob, Seldon, OpenAI, etc.

New secret:
streamlit-auth-secrets
→ secrets.toml
→ used by Streamlit st.login()
```

## What to create in Key Vault

Create a **new Key Vault secret** called:

```text
streamlit-secrets-toml
```

Value:

```toml
[auth]
redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback"
cookie_secret = "LONG_RANDOM_VALUE"
client_id = "YOUR_SSO_APP_CLIENT_ID"
client_secret = "YOUR_SSO_APP_CLIENT_SECRET"
server_metadata_url = "https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0/.well-known/openid-configuration"
```

## Why not use the previous one?

Because your previous one is JSON inside an environment variable:

```json
{
  "client_id": "...",
  "client_secret": "...",
  "az_tenant_id": "..."
}
```

But Streamlit wants TOML like this:

```toml
[auth]
client_id = "..."
client_secret = "..."
```

You *could* generate `secrets.toml` from the JSON at container startup, but that adds unnecessary complexity. A separate Key Vault secret is simpler, cleaner, and safer.

## Final recommendation

Use:

```text
New Key Vault secret: streamlit-secrets-toml
New Kubernetes secret created by ExternalSecret: streamlit-auth-secrets
Mounted file: /app/.streamlit/secrets.toml
```

Keep your existing `STORAGE_SECRETS` exactly for backend/storage/model configuration.
