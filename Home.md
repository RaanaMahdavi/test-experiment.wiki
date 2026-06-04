Almost correct, but **not fully valid JSON yet**.

Problems:

1. Your last value uses curly quotes:

```json
"SAML_IDP_SLO_URL": “” 
```

It must be normal double quotes:

```json
"SAML_IDP_SLO_URL": ""
```

2. You are missing:

```json
"SAML_IDP_CERT": ""
```

3. Earlier you had `KV_AZURE_DOCINTEL_KEY`; in this version it is missing. Add it back if your app needs it.

Use this corrected format:

```json
{
  "KV_AZURE_STORAGE_CONNECTION_STRING": "",
  "KV_AZURE_STORAGE_CONTAINER_INCOMING": "contractcontainer",
  "KV_AZURE_STORAGE_CONTAINER_PROCESSED": "outputcontainer",
  "KV_ARTIFACTORY_USERNAME": "m68j739rana",
  "KV_ARTIFACTORY_API_KEY": "",
  "KV_AZURE_OPENAI_KEY": "",
  "KV_AZURE_OPENAI_ENDPOINT": "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0",
  "KV_AZURE_OPENAI_DEPLOYMENT": "gpt-4o",
  "KV_AZURE_DOCINTEL_ENDPOINT": "https://procurement-document-intelligence.cognitiveservices.azure.com",
  "KV_AZURE_DOCINTEL_KEY": "",

  "AUTH_COOKIE_SECRET": "",
  "ALLOWED_GROUP_IDS": "",
  "SAML_SP_BASE_URL": "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net",
  "SAML_IDP_ENTITY_ID": "",
  "SAML_IDP_SSO_URL": "",
  "SAML_IDP_SLO_URL": "",
  "SAML_IDP_CERT": ""
}
```

For first testing, you can set:

```json
"SAML_IDP_SLO_URL": "same value as SAML_IDP_SSO_URL"
```

Also: you pasted a real-looking OpenAI key. Rotate/change it if that was an actual secret.
