[auth]
redirect_uri = "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net/oauth2callback"
cookie_secret = "PASTE_LONG_RANDOM_VALUE_HERE"
client_id = "PASTE_YOUR_SSO_APP_CLIENT_ID_HERE"
client_secret = "PASTE_YOUR_SSO_APP_CLIENT_SECRET_HERE"
server_metadata_url = "https://login.microsoftonline.com/PASTE_TENANT_ID_HERE/v2.0/.well-known/openid-configuration"


python -c "import secrets; print(secrets.token_urlsafe(64))"