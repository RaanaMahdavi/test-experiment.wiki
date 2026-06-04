Yes. Based on your current files, **do not add new Helm deployment/service files**. You can run Streamlit and SAML auth in the **same pod** and expose two ports through the **same Kubernetes Service**.

Your current deployment already reads `STORAGE_SECRETS` from `procurement-web-app-storage-secret`, so we keep that. Your current ingress sends every path to the same service port, so we only need to change it so `/login`, `/logout`, and `/saml` go to port `8000`, while `/` stays on Streamlit port `8080`. 

---

# Change 1 — `deployment.yaml`

File:

```text
helm/charts/procurement-web-app/templates/deployment.yaml
```

## Why?

Currently the pod only exposes Streamlit on port `8501`. We need to also run FastAPI SAML auth on port `8000`.

## Change this part

Find:

```yaml
imagePullPolicy: {{ .Values.image.pullPolicy }}

env:
```

Change it to:

```yaml
imagePullPolicy: {{ .Values.image.pullPolicy }}

command: ["/bin/sh", "-c"]
args:
  - |
    uvicorn auth_server:app --host 0.0.0.0 --port 8000 &
    streamlit run app.py --server.port=8501 --server.address=0.0.0.0

env:
```

## Then change ports

Find:

```yaml
ports:
  - name: http
    containerPort: {{ .Values.containerPort | default 8501 }}
    protocol: TCP
```

Change to:

```yaml
ports:
  - name: http
    containerPort: {{ .Values.containerPort | default 8501 }}
    protocol: TCP

  - name: auth
    containerPort: 8000
    protocol: TCP
```

That is all for `deployment.yaml`.

---

# Change 2 — `service.yaml`

File:

```text
helm/charts/procurement-web-app/templates/service.yaml
```

## Why?

Your service currently exposes only Streamlit. We need the same service to also expose FastAPI auth on port `8000`.

## Replace current file with this

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "procurement-web-app.fullname" . }}
  labels:
    {{- include "procurement-web-app.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
      name: http

    - port: 8000
      targetPort: auth
      protocol: TCP
      name: auth

  selector:
    {{- include "procurement-web-app.selectorLabels" . | nindent 4 }}
```

This keeps your existing app service and only adds the second port.

---

# Change 3 — `ingress.yaml`

File:

```text
helm/charts/procurement-web-app/templates/ingress.yaml
```

## Why?

Currently all paths go to:

```yaml
port:
  number: {{ $.Values.service.port }}
```

That means `/login` and `/saml/acs` would go to Streamlit, which is wrong. They must go to FastAPI on port `8000`.

## Replace only the `paths:` block

Find this part:

```yaml
paths:
  {{- range .paths }}
  - path: {{ .path }}
    {{- with .pathType }}
    pathType: {{ . }}
    {{- end }}
    backend:
      service:
        name: {{ include "procurement-web-app.fullname" $ }}
        port:
          number: {{ $.Values.service.port }}
  {{- end }}
```

Replace it with this:

```yaml
paths:
  - path: /login
    pathType: Prefix
    backend:
      service:
        name: {{ include "procurement-web-app.fullname" $ }}
        port:
          number: 8000

  - path: /logout
    pathType: Prefix
    backend:
      service:
        name: {{ include "procurement-web-app.fullname" $ }}
        port:
          number: 8000

  - path: /saml
    pathType: Prefix
    backend:
      service:
        name: {{ include "procurement-web-app.fullname" $ }}
        port:
          number: 8000

  - path: /
    pathType: Prefix
    backend:
      service:
        name: {{ include "procurement-web-app.fullname" $ }}
        port:
          number: {{ $.Values.service.port }}
```

Important: `/` must stay last.

---

# Change 4 — `helm/values/andromedadev/procurement-web-app.yaml`

## Why?

You need a new image after adding Python code.

Change:

```yaml
tag: "1.0.0"
```

to:

```yaml
tag: "1.0.1"
```

Do not change `service.port`. Keep:

```yaml
service:
  port: 8080
```

Do not change `containerPort`. Keep:

```yaml
containerPort: 8501
```

---

# Change 5 — `pipelines/azure-pipeline.yaml`

## Why?

The pipeline must build the same new tag that Helm deploys.

Change:

```yaml
- name: IMAGE_TAG
  value: '1.0.0'
```

to:

```yaml
- name: IMAGE_TAG
  value: '1.0.1'
```

---

# Change 6 — `app.py`

File:

```text
web-app/apps/src/app.py
```

## Why?

Streamlit must block users until SAML login creates the cookie.

Add this import:

```python
from itsdangerous import URLSafeTimedSerializer, BadSignature, SignatureExpired
```

After this existing block:

```python
storage_config = json.loads(os.environ.get("STORAGE_SECRETS", "{}"))
if not storage_config:
    fatal_user(UI.MISSING_CONFIG)
```

add:

```python
COOKIE_NAME = "procurement_auth"
AUTH_COOKIE_SECRET = storage_config.get("AUTH_COOKIE_SECRET", "").strip()
auth_serializer = URLSafeTimedSerializer(AUTH_COOKIE_SECRET)


def get_current_user():
    if not AUTH_COOKIE_SECRET:
        return None

    token = st.context.cookies.get(COOKIE_NAME)

    if not token:
        return None

    try:
        return auth_serializer.loads(token, max_age=8 * 60 * 60)
    except (BadSignature, SignatureExpired):
        return None
```

After this line:

```python
st.set_page_config(page_title="Procurement Web App", layout="wide", initial_sidebar_state="expanded")
```

add:

```python
current_user = get_current_user()

if not current_user:
    st.title("Procurement Web App")
    st.write("Please log in with your NN account to continue.")
    st.link_button("Log in with Microsoft", "/login")
    st.stop()
```

After this block:

```python
if os.path.exists(logo_path):
    st.sidebar.image(logo_path, use_column_width=True)
    st.sidebar.markdown("<br>", unsafe_allow_html=True)
```

add:

```python
st.sidebar.markdown("<div class='sidebar-title'>User</div>", unsafe_allow_html=True)
st.sidebar.write(current_user.get("email", "Authenticated user"))
st.sidebar.link_button("Logout", "/logout")
```

---

# Change 7 — add `auth_server.py`

File:

```text
web-app/apps/src/auth_server.py
```

This new Python file **is necessary**. Without it, there is nothing to handle `/login` and `/saml/acs`.

Paste the FastAPI SAML code there.

---

# Change 8 — requirements

Add:

```text
fastapi
uvicorn
python3-saml
itsdangerous
python-multipart
```

Why: these are needed for the FastAPI SAML server, cookie signing, and SAML POST callback.

---

# Do not change these

Do **not** change these now:

```text
procurement-web-app-storage-secret
service.port: 8080
containerPort: 8501
healthcheck-path: /
healthcheck-port: "8501"
```

Why: your Streamlit app already works on these settings. We only add auth beside it.

---

# Final exact list

Change only:

```text
deployment.yaml
service.yaml
ingress.yaml
app.py
requirements.txt
auth_server.py
helm/values/andromedadev/procurement-web-app.yaml
pipelines/azure-pipeline.yaml
```

Do not create new Helm files.
