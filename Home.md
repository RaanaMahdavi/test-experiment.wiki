apiVersion: v1
kind: Secret
metadata:
  name: procurement-web-app-storage-secret
  namespace: procurement-app  # Change to your namespace
type: Opaque
stringData:
  STORAGE_SECRETS: |
    {
      
      "KV_AZURE_STORAGE_CONNECTION_STRING": "DefaultEndpointsProtocol=https;AccountName=storageprocurementml;AccounfXD0v9ICorVAFAmh+AStNw2Whg==;En",
      "KV_AZURE_STORAGE_CONTAINER_INCOMING": "contractcontainer",
      "KV_AZURE_STORAGE_CONTAINER_PROCESSED": "outputcontainer",
      "KV_ARTIFACTORY_USERNAME": "m68j739rana",
      "KV_ARTIFACTORY_API_KEY": "",
      "KV_AZURE_OPENAI_KEY": "",
      "KV_AZURE_OPENAI_ENDPOINT": "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0",
      "KV_AZURE_OPENAI_DEPLOYMENT": "gpt-4o",
      "KV_AZURE_DOCINTEL_ENDPOINT": "https://procurement-document-intelligence.cognitiveservices.azure.com",
      "KV_AZURE_DOCINTEL_KEY": "",
      "SELDON_INFER_URL":"https://seldon.eas-seldon-dt.seldon-dt-k8s.nn-cloud.net/seldon/nn-procurement-app-dev/v2/pipelines/contract-generator-pl/infer",
      "SELDON_SCOPE":"https://management.azure.com/.default",
      "client_id": "69b68ef3-7578-433b-8516-6e1393c68314",
      "client_secret": "YFn8Q~uHu~zxHlPhndkppH8xZe0.yaMt_6ixvc8G",
      "az_tenant_id": "fed95e69-8d73-43fe-affb-a7d85ede36fb",
      "AUTH_COOKIE_SECRET": "3d94973cd52eda79da14f8c4374402a50db45dc586d070e2301f045e4b43ec38",
      "ALLOWED_GROUP_IDS": "4e2d1715-cd09-4e47-b083-fba58deaa2a7",
      "SAML_SP_BASE_URL": "https://procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net",
      "SAML_IDP_ENTITY_ID": "https://sts.windows.net/fed95e69-8d73-43fe-affb-a7d85ede36fb/",
      "SAML_IDP_SSO_URL": "https://login.microsoftonline.com/fed95e69-8d73-43fe-affb-a7d85ede36fb/saml2",
      "SAML_IDP_SLO_URL": "https://login.microsoftonline.com/fed95e69-8d73-43fe-affb-a7d85ede36fb/saml2",
      "SAML_IDP_CERT": ""
    }
