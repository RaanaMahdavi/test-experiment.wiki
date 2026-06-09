Now do this. Very important: **Azure SAML Enterprise App alone is not enough**. Something in front of Streamlit must consume the SAML response and then send headers to `app.py`.

Your current `app.py` does **not** process SAML XML. It only checks headers like email and groups. 

So the exact setup is:

```text
Azure Entra SAML App
        ↓
SAML Auth Gateway / Proxy
        ↓
Your Streamlit app
```

Your current ingress is **ALB**, but your YAML has **NGINX auth annotations**, which will not work with ALB. ALB authentication supports Cognito/OIDC, not plain SAML auth annotations. ([[Kubernetes SIGs](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.15/guide/ingress/annotations/?ref=traefik.io&utm_source=chatgpt.com)][1])

---

## 1. In Azure Enterprise App, set these values

Go to:

```text
Enterprise applications
→ P-prc-app-sso-saml
→ Single sign-on
→ SAML
→ Basic SAML Configuration
```

Set:

```text
Identifier / Entity ID:
procurement-web-app
```

or better, use the value required by your company auth gateway.

Set:

```text
Reply URL / ACS URL:
https://<AUTH-GATEWAY-HOST>/saml/acs
```

Not your Streamlit URL directly, unless Streamlit itself is running a SAML library, which it is not.

Set:

```text
Sign on URL:
https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net
```

Microsoft Entra SAML setup needs values like Identifier and Reply URL/ACS URL, and the Reply URL must match where Entra sends the SAML response after login. ([[Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso?utm_source=chatgpt.com)][2])

---

## 2. In Azure, add user/group access

Go to:

```text
Enterprise applications
→ P-prc-app-sso-saml
→ Users and groups
→ Add user/group
```

Add the group you already have:

```text
4e2d1715-cd09-4e47-b083-fba58deaa2a7
```

This same group is already used in your secret as:

```json
"ALLOWED_GROUP_IDS": "4e2d1715-cd09-4e47-b083-fba58deaa2a7"
```

Your `app.py` checks this value against incoming group headers. 

---

## 3. Fix your Kubernetes secret

In your `sso-auth-secrets.yaml`, change this:

```json
"AUTH_COOKIE_SECRET": ""
```

to a long random value:

```json
"AUTH_COOKIE_SECRET": "put-a-long-random-secret-here-at-least-32-characters"
```

For example:

```json
"AUTH_COOKIE_SECRET": "procurement-app-sso-session-secret-change-this-2026"
```

Also add or keep:

```json
"SAML_AUTH_ENABLED": "true",
"SAML_DEV_BYPASS": "false",
"ALLOWED_GROUP_IDS": "4e2d1715-cd09-4e47-b083-fba58deaa2a7"
```

So this part should become:

```json
"SAML_AUTH_ENABLED": "true",
"SAML_DEV_BYPASS": "false",
"AUTH_COOKIE_SECRET": "procurement-app-sso-session-secret-change-this-2026",
"ALLOWED_GROUP_IDS": "4e2d1715-cd09-4e47-b083-fba58deaa2a7",
"SAML_IDP_SLO_URL": "https://login.microsoftonline.com/.../saml2"
```

Do **not** commit real secrets to Git.

---

## 4. Change `values.yaml`

In your current `values.yaml`, remove this part for now:

```yaml
authGateway:
  enabled: true
  annotations:
    nginx.ingress.kubernetes.io/auth-url: "https://<auth-gateway-host>/oauth2/auth"
    nginx.ingress.kubernetes.io/auth-signin: "https://<auth-gateway-host>/oauth2/start?rd=$escaped_request_uri"
    nginx.ingress.kubernetes.io/auth-response-headers: "x-forwarded-email,x-forwarded-user,x-forwarded-groups,x-auth-request-email,x-auth-request-user,x-auth-request-groups"
```

Because your ingress uses:

```yaml
kubernetes.io/ingress.class: alb
```

and those `nginx.ingress...` annotations are not for ALB. 

Replace it with this temporarily:

```yaml
authGateway:
  enabled: false
  annotations: {}
```

Your ingress block should look like this:

```yaml
ingress:
  enabled: true
  classname: ""
  annotations:
    alb.ingress.kubernetes.io/inbound-cidrs: "100.64.0.0/16,10.0.0.0/8"
    alb.ingress.kubernetes.io/group.name: procurement-web-app-procurement-app
    alb.ingress.kubernetes.io/target-type: "ip"
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/actions.ssl-redirect: '{"Type": "redirect", "RedirectConfig": { "Protocol": "HTTPS", "Port": "443", "StatusCode": "HTTP_301"}}'
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/healthcheck-path: /
    alb.ingress.kubernetes.io/healthcheck-port: "8501"

  authGateway:
    enabled: false
    annotations: {}

  hosts:
    - host: procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net
      paths:
        - path: /
          pathType: Prefix
```

This does **not** enable SSO yet. It only removes the wrong NGINX config.

---

## 5. Ask your platform/security team for the missing gateway details

Send them this exact message:

```text
Hi,

I created the Entra Enterprise Application:

P-prc-app-sso-saml | SAML-based Sign-on

Our app is a Streamlit app deployed behind ALB ingress on Andromeda:

https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net

The Streamlit app does not process SAML directly. It expects the SAML/auth gateway to authenticate the user before the request reaches the app and forward these headers:

x-forwarded-email or x-auth-request-email
x-forwarded-groups or x-auth-request-groups

Could you please provide the correct company SAML auth gateway configuration for ALB/Andromeda, including:

1. The ACS / Reply URL I should put in the Entra SAML app
2. The Entity ID / Identifier I should use
3. The auth gateway URL or ingress annotations needed
4. Which headers will be forwarded to the backend
5. Whether groups will be forwarded as Azure group object IDs

The allowed group ID for the app is:
4e2d1715-cd09-4e47-b083-fba58deaa2a7

Thanks.
```

This is the missing piece. Without this gateway/proxy, your SAML app in Azure cannot protect Streamlit.

---

## 6. Keep `app.py` almost unchanged

Your `app.py` already has:

```python
enforce_saml_auth()
```

Keep it.

But I recommend changing the login page message to make the error clearer.

Change this:

```python
_render_login_page("No SSO identity header found. Ensure SAML auth is enabled at ingress/app registry.")
```

to this:

```python
_render_login_page(
    "No SSO identity header found. The SAML gateway did not forward user identity headers to the app."
)
```

That is all I would change in `app.py` for now.

---

## Final answer: change what to what

### Change 1 — secret

From:

```json
"AUTH_COOKIE_SECRET": ""
```

To:

```json
"AUTH_COOKIE_SECRET": "some-long-random-secret-value"
```

Add:

```json
"SAML_AUTH_ENABLED": "true",
"SAML_DEV_BYPASS": "false"
```

---

### Change 2 — values.yaml

From:

```yaml
authGateway:
  enabled: true
  annotations:
    nginx.ingress.kubernetes.io/auth-url: "https://<auth-gateway-host>/oauth2/auth"
    nginx.ingress.kubernetes.io/auth-signin: "https://<auth-gateway-host>/oauth2/start?rd=$escaped_request_uri"
    nginx.ingress.kubernetes.io/auth-response-headers: "x-forwarded-email,x-forwarded-user,x-forwarded-groups,x-auth-request-email,x-auth-request-user,x-auth-request-groups"
```

To:

```yaml
authGateway:
  enabled: false
  annotations: {}
```

until your platform team gives you the correct ALB/SAML gateway config.

---

### Change 3 — Azure

Do **not** set the Streamlit app URL as Reply URL unless Streamlit itself handles SAML.

Use:

```text
Reply URL / ACS URL = auth gateway ACS URL
```

not:

```text
Reply URL / ACS URL = Streamlit app URL
```

---

So your next real action is: **ask platform/security for the SAML auth gateway ACS URL and header-forwarding configuration**. Your app side is almost ready.

[1]: https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.15/guide/ingress/annotations/?ref=traefik.io&utm_source=chatgpt.com "Ingress annotations - AWS Load Balancer Controller"
[2]: https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso?utm_source=chatgpt.com "Enable SAML single sign-on for an enterprise application"