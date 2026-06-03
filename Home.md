Yes, **the order matters a bit**.

Your old secret will stay in place **as long as you create the new SSO secret with a different name**.
So do **not** reuse this old name:

```yaml
procurement-web-app-storage-secret
```

Use a new name:

```yaml
streamlit-auth-secrets
```

Then Kubernetes will keep both secrets.

---

## Step 1 — Create a new YAML file locally

Create a new file, for example:

```text
streamlit-auth-secret.yaml
```

Put this inside:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: streamlit-auth-secrets
  namespace: procurement-app
type: Opaque
stringData:
  secrets.toml: |
    auth = { redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback", cookie_secret = "YOUR_LONG_COOKIE_SECRET", client_id = "YOUR_SSO_CLIENT_ID", client_secret = "YOUR_SSO_CLIENT_SECRET", server_metadata_url = "https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0/.well-known/openid-configuration" }
```

Replace:

```text
YOUR_LONG_COOKIE_SECRET
YOUR_SSO_CLIENT_ID
YOUR_SSO_CLIENT_SECRET
YOUR_TENANT_ID
```

This one-line TOML format is okay because it is valid TOML.

---

## Step 2 — Apply only this new secret

Run:

```bash
kubectl apply -f streamlit-auth-secret.yaml
```

This will create/update only:

```text
streamlit-auth-secrets
```

It will **not touch** your old storage secret, because the name is different.

You can verify:

```bash
kubectl get secret -n procurement-app
```

You should see both:

```text
procurement-web-app-storage-secret
streamlit-auth-secrets
```

---

## Step 3 — Update Helm values to mount the new secret

In your file:

```text
helm/values/andromedadev/procurement-web-app.yaml
```

replace:

```yaml
volumes: []
volumeMounts: []
```

with:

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

Your chart already has `volumes` and `volumeMounts` placeholders, so this is the correct place to add the mount. 

Important: `/app` must be the folder where Streamlit runs from. If your Dockerfile uses another working directory, the mount path must be adjusted.

---

## Step 4 — Update `requirements.txt`

Add:

```txt
Authlib>=1.3.2
```

Also make sure Streamlit is new enough:

```txt
streamlit>=1.42.0
```

---

## Step 5 — Update `app.py`

In your `app.py`, you already have:

```python
st.set_page_config(page_title="Procurement Web App", layout="wide", initial_sidebar_state="expanded")
```

Add this **immediately after it**:

```python
# ============================================================
# SSO LOGIN
# ============================================================
if not st.user.is_logged_in:
    st.title("Procurement Web App")
    st.write("Please log in with your NN account to continue.")
    st.button("Log in with Microsoft", on_click=st.login)
    st.stop()

logged_in_user = (
    st.user.get("email")
    or st.user.get("preferred_username")
    or st.user.get("name")
)
```

Your current app already loads app/storage/Seldon secrets from `STORAGE_SECRETS`, so keep that as it is. The new SSO secret is separate. 

Then in your sidebar section, add for example:

```python
st.sidebar.markdown("<div class='sidebar-title'>User</div>", unsafe_allow_html=True)
st.sidebar.write(f"Logged in as: {logged_in_user}")
st.sidebar.button("Log out", on_click=st.logout)
```

---

## Step 6 — Commit and deploy normally

Commit these changes:

```text
streamlit-auth-secret.yaml    # optional, but be careful: this contains secrets
helm/values/andromedadev/procurement-web-app.yaml
app.py
requirements.txt
```

Important: **do not commit `streamlit-auth-secret.yaml` if it contains real secrets** unless your company process allows that. Usually secrets should not go to Git.

Then run your normal deployment pipeline. Your pipeline already deploys the Helm chart through:

```bash
helm template procurement-web-app helm/charts/procurement-web-app --values helm/values/andromedadev/procurement-web-app.yaml | andromeda app deploy procurement-web-app -f -
```

so after the Helm values update, the pod should mount the secret automatically during deployment. 

---

## Correct order summary

Do it in this order:

```text
1. Create new Kubernetes secret YAML: streamlit-auth-secret.yaml
2. kubectl apply -f streamlit-auth-secret.yaml
3. Update Helm values to mount streamlit-auth-secrets
4. Update app.py with st.login()
5. Update requirements.txt
6. Rebuild/redeploy the app
7. Test the URL
```

The old secret stays in place because you are creating a new secret with a new name.
