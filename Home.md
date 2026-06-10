**SSO Simple Document**
This app uses two layers for login and access:

1. Layer 1: Ingress/Gateway (outside the app)
This is where a real SSO login page and redirect should happen.

2. Layer 2: App authorization (inside Streamlit)
After gateway login, the app reads user headers and checks allowed groups.

If Layer 1 is missing, users will not see a login page before the app.

---

**1. Core Concept In Simple Words**
1. SAML login page is normally not created by Streamlit itself.
2. Streamlit can check who the user is, but it needs user identity headers from upstream.
3. Those headers come from ingress/gateway only after SSO is enabled there.
4. So:
   - Ingress does login challenge.
   - App does final allow/deny by group.

---

**2. What You Already Completed**
1. App-side SAML checks are added and deployed in app.py.
2. SAML-related secret values exist in sso-auth-secrets.yaml.
3. You applied the secret and restarted deployment successfully.
4. You verified inside pod that SAML markers exist in running app code.
5. You pushed your branch with these changes.

Meaning:
1. Your app is now ready to enforce user/group checks.
2. Your deployment is picking up your new app code.

---

**3. Why You Still Do Not See Login Page**
1. Live ingress has no auth markers.
2. That means ingress is just routing traffic to app.
3. No SSO challenge is happening before app load.

You verified this already:
1. Pod has SAML code.
2. Ingress has no auth annotations/policy.
3. Therefore no pre-login page appears.

---

**4. What Is Still Missing**
1. Ingress SSO policy configuration for this host.
2. Correct platform-approved auth settings for ALB/Andromeda path.
3. Header forwarding config so app receives user and groups.

Without this:
1. No login redirect page.
2. App cannot get real authenticated identity from gateway.

---

**5. What You Need To Ask Platform Team**
Ask exactly for:

1. Enable standard SAML ingress/gateway policy for host procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net.
2. Share exact ingress auth config used by one working app in same platform.
3. Confirm forwarded header names for:
   - user/email
   - groups
4. Confirm sign-in/sign-out flow paths if required by platform.

Why these are needed:
1. Only they know the correct production auth package and ALB-compatible configuration.
2. Wrong annotation type (for example nginx style on ALB) will not work.
3. Your app logic depends on exact header names.

---

**6. What You Can Do Yourself Right Now**
1. Keep app and secret as-is.
2. Keep SAML_AUTH_ENABLED true and SAML_DEV_BYPASS false in sso-auth-secrets.yaml.
3. Re-apply secret and restart when values change.
4. Validate pod contains SAML markers (already done).

---

**7. Final State Summary**
Completed:
1. App-side SAML authorization logic.
2. Secret deployment.
3. Pod rollout with updated code.

Pending:
1. Ingress/gateway SSO enablement.

Root reason of current behavior:
1. App is ready.
2. Ingress SSO is not enabled yet.

---

If you want, I can write this into a repository file like docs/saml-sso-status.md in one step.