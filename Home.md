apiVersion: v1
kind: Secret
metadata:
  name: procurement-web-app-storage-secret
  namespace: procurement-app
type: Opaque
stringData:
  STORAGE_SECRETS: |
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
      "SELDON_INFER_URL": "https://seldon.eas-seldon-dt.seldon-dt-k8s.nn-cloud.net/seldon/nn-procurement-app-dev/v2/pipelines/contract-generator-pl/infer",
      "SELDON_SCOPE": "https://management.azure.com/.default",
      "client_id": "",
      "client_secret": "",
      "az_tenant_id": "",

      "AUTH_COOKIE_SECRET": "",
      "ALLOWED_GROUP_IDS": "",
      "SAML_SP_BASE_URL": "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net",
      "SAML_IDP_ENTITY_ID": "",
      "SAML_IDP_SSO_URL": "",
      "SAML_IDP_SLO_URL": "",
      "SAML_IDP_CERT": ""
    }