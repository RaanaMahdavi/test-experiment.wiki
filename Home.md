Those values are **not the values you type into “Basic SAML Configuration”**.

They are mostly values you put in your **Kubernetes secret** or in the **SAML gateway/proxy config**.

In Azure **Basic SAML Configuration**, you only set things like:

```text
Identifier / Entity ID
Reply URL / ACS URL
Sign-on URL
Logout URL
```

Microsoft’s SAML setup expects the app/service-provider side to provide values such as Identifier and Reply URL; the Reply URL must match the Assertion Consumer Service URL where the SAML response is sent. ([[Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso?utm_source=chatgpt.com)][1])

---

## The simple explanation

You have two sides:

```text
Azure Entra = Identity Provider / IdP
Your app or gateway = Service Provider / SP
```

Your values mean this:

```json
"AUTH_COOKIE_SECRET": "xxx"
```

Goes to **Kubernetes secret**, not Azure Basic SAML Configuration.

```json
"ALLOWED_GROUP_IDS": "xxx"
```

Goes to **Kubernetes secret / app config**, and the same group should be assigned to the Enterprise App.

```json
"SAML_SP_BASE_URL": "https://procurement-web-app..."
```

This is your app base URL. It can help construct the SP URLs.

```json
"SAML_IDP_ENTITY_ID": "https://sts.windows.net/xxx/"
"SAML_IDP_SSO_URL": "xxx"
"SAML_IDP_SLO_URL": "xxx"
"SAML_IDP_CERT": "xxx"
```

These come **from Azure** and go into the **SAML gateway/proxy**, not into Basic SAML Configuration.

---

# What to put in Azure Basic SAML Configuration

Go to:

```text
Enterprise applications
→ P-prc-app-sso-saml
→ Single sign-on
→ SAML
→ Basic SAML Configuration
```

Set it like this **only if your gateway/app handles SAML at these paths**:

```text
Identifier / Entity ID:
https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/saml/metadata
```

```text
Reply URL / ACS URL:
https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/saml/acs
```

```text
Sign-on URL:
https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net
```

```text
Logout URL:
https://login.microsoftonline.com/.../saml2
```

But be careful: your current `app.py` does **not** have `/saml/acs` or `/saml/metadata` endpoints. Your `app.py` only reads headers after SSO is done. 

So these URLs are only correct if your **SAML proxy/auth gateway** provides those endpoints.

---

# What to change in your secret

In your `sso-auth-secrets.yaml`, keep these:

```json
"SAML_AUTH_ENABLED": "true",
"SAML_DEV_BYPASS": "false",
"AUTH_COOKIE_SECRET": "xxx",
"ALLOWED_GROUP_IDS": "xxx",
"SAML_IDP_ENTITY_ID": "https://sts.windows.net/xxx/",
"SAML_IDP_SSO_URL": "xxx",
"SAML_IDP_SLO_URL": "xxx",
"SAML_IDP_CERT": "xxx"
```

But understand this clearly:

Your current `app.py` uses only:

```python
SAML_AUTH_ENABLED
SAML_DEV_BYPASS
AUTH_COOKIE_SECRET
ALLOWED_GROUP_IDS
SAML_IDP_SLO_URL
```

It does **not** use:

```python
SAML_SP_BASE_URL
SAML_IDP_ENTITY_ID
SAML_IDP_SSO_URL
SAML_IDP_CERT
```

So just adding those values to the secret will **not make SAML login work**. Your current app is not doing SAML validation. It is only checking headers. 

---

# What you must do next

You need one of these:

## Option 1 — Company SAML gateway

This is the best option.

Ask your platform/security team:

```text
I created the Entra SAML Enterprise App: P-prc-app-sso-saml.

Our Streamlit app is behind ALB/Andromeda:

https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net

The Streamlit app does not process SAML directly. It expects identity headers:

x-forwarded-email
x-forwarded-groups

Can you give me the SAML auth gateway ACS URL, Entity ID, and the ingress annotations/configuration needed to forward these headers to the app?
```

Then your `app.py` can stay as it is.

---

## Option 2 — Add a SAML proxy container yourself

For example:

```text
User
 → Azure SAML login
 → SAML proxy
 → Streamlit app
```

The SAML proxy handles:

```text
/saml/metadata
/saml/acs
/login
/logout
```

Then it forwards headers to Streamlit:

```text
x-forwarded-email
x-forwarded-groups
```

This requires extra deployment work, so I would not start here unless your platform team has no gateway.

---

# What not to do

Do **not** put this in Azure Basic SAML Configuration:

```json
"AUTH_COOKIE_SECRET": "xxx"
```

Do **not** put this there either:

```json
"ALLOWED_GROUP_IDS": "xxx"
```

Do **not** expect this to work just because you filled the secret:

```json
"SAML_IDP_SSO_URL": "xxx",
"SAML_IDP_CERT": "xxx"
```

Your Streamlit app currently does not consume those values.

---

## In one sentence

You have configured the **Azure IdP side**, but you still need the **SAML Service Provider / gateway side**; your Streamlit `app.py` is only ready to receive authenticated headers, not to perform SAML login itself.

[1]: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso?utm_source=chatgpt.com "Enable SAML single sign-on for an enterprise application"