apiVersion: v1
kind: Secret
metadata:
  name: procurement-web-app-storage-secret
  namespace: procurement-app  # Change to your namespace
type: Opaque
stringData:
  STORAGE_SECRETS: |
    {
      "client_id": "xxx",
      "client_secret": "xxx", 
      "az_tenant_id": "xxx",   
      "KV_AZURE_STORAGE_CONNECTION_STRING": "DefaultEndpointsProtocol=https;...",
      "KV_AZURE_STORAGE_CONTAINER_INCOMING": "contractcontainer",
      "KV_AZURE_STORAGE_CONTAINER_PROCESSED": "outputcontainer",
      "KV_ARTIFACTORY_USERNAME": "m68j739rana",
      "KV_ARTIFACTORY_API_KEY": "...",
      "KV_AZURE_OPENAI_KEY": "",
      "KV_AZURE_OPENAI_ENDPOINT": "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0",
      "KV_AZURE_OPENAI_DEPLOYMENT": "gpt-4o",
      "KV_AZURE_DOCINTEL_ENDPOINT": "https://procurement-document-intelligence.cognitiveservices.azure.com",
      "KV_AZURE_DOCINTEL_KEY": "xxx",
      "SELDON_INFER_URL":"https://seldon.eas-seldon-dt.seldon-dt-k8s.nn-cloud.net/seldon/nn-procurement-app-dev/v2/pipelines/contract-generator-pl/infer",
      "SELDON_SCOPE":"https://management.azure.com/.default"
    }


 