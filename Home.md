apiVersion: v1
kind: Secret
metadata:
  name: procurement-web-app-storage-secret
  namespace: procurement-app  # Change to your namespace
type: Opaque
stringData:
  STORAGE_SECRETS: |
    {
      
      "KV_AZURE_STORAGE_CONNECTION_STRING": "DefaultEndpointsProtocol=https;AccountName=storageprocurementml;AccountKey=3O6WVU7snhNjZ3sem0Vd0JqIxgdYg9SGRlD2eNJeju2QBdrCP+iK7n6SeyCyfXD0v9ICorVAFAmh+AStNw2Whg==;EndpointSuffix=core.windows.net",
      "KV_AZURE_STORAGE_CONTAINER_INCOMING": "contractcontainer",
      "KV_AZURE_STORAGE_CONTAINER_PROCESSED": "outputcontainer",
      "KV_ARTIFACTORY_USERNAME": "m68j739rana",
      "KV_ARTIFACTORY_API_KEY": "eyJ2ZXIiOiIyIiwidHlwIjoiSldUIiwiYWxnIjoiUlMyNTYiLCJraWQiOiJyTEdGWTFlXzVDZjNpZ1dULU1Uam9DeFd1dExkU3dWQ2FRdzVQdWVBQmNrIn0.eyJzdWIiOiJqZmFjQDAxaDQzYWY0djRwbnRyMThqN2pjODMwNjgxL3VzZXJzL25uLXByb2N1cmVtZW50LWFwcGxpY2F0aW9uLW5wYS1ydyIsInNjcCI6ImFwcGxpZWQtcGVybWlzc2lvbnMvZ3JvdXBzOnJlYWRlcnMsbm4tcHJvY3VyZW1lbnQtYXBwbGljYXRpb24tbnBhLXJ3IiwiYXVkIjoiKkAqIiwiaXNzIjoiamZhY0AwMWg0M2FmNHY0cG50cjE4ajdqYzgzMDY4MSIsImV4cCI6MTc4NTM0NTc1NiwiaWF0IjoxNzUzNzg4MTU2LCJqdGkiOiJlZDhiYTgxOS1kZDljLTQ5ZWQtYjgyYi1lZjU4ODY0YjE5YWMifQ.xP1n4z7bfYdldZOT4l6x45A_a73oJi-FNni9iFKV_TvYiX9ws8H2VganmsI19X5nL0LAMKQMhFOZwDEDKrcG3Ni4fiImSqOMiHj2v3P_8No-NWYURFdGcYxATIKQQRQSf5444bYdJYY8EJUQAMONtCsvGe8G8SGgGM3Yo6uKTkRb61xsHVun55leP4yTI8cbzAZu3BEYvwwueZWLuU8ksj9bZZ1OhD0_V769K-EzeWX9GCVPdb6Fy0ZB2YjZk7U-GOz-BfOJypF49hyQPqnGJppYFebl-Krz5_O29kFVLrlUJWiPnQ5InYeMJgKgpQ5ERxVCGTkeabvYJEvJxbc3sg",
      "KV_AZURE_OPENAI_KEY": "4997a1c519a447dd89b3fbb111f2d478",
      "KV_AZURE_OPENAI_ENDPOINT": "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0",
      "KV_AZURE_OPENAI_DEPLOYMENT": "gpt-4o",
      "KV_AZURE_DOCINTEL_ENDPOINT": "https://procurement-document-intelligence.cognitiveservices.azure.com",
      "KV_AZURE_DOCINTEL_KEY": "6j9KSZQfPYsUJW0qEQbIh6iWsUpxd5Q88I7MbKn9HpySLb5ioNBsJQQJ99BLAC5RqLJXJ3w3AAALACOGsXAn",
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
      "SAML_IDP_CERT": "MIIC8DCCAdigAwIBAgIQXFPTt925ZL1OuFtzfFmWFzANBgkqhkiG9w0BAQsFADA0MTIwMAYDVQQD
      EylNaWNyb3NvZnQgQXp1cmUgRmVkZXJhdGVkIFNTTyBDZXJ0aWZpY2F0ZTAeFw0yNjA2MDQwNzU1
      MThaFw0yOTA2MDQwNzU1MThaMDQxMjAwBgNVBAMTKU1pY3Jvc29mdCBBenVyZSBGZWRlcmF0ZWQg
      U1NPIENlcnRpZmljYXRlMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzXTOzTblv7tx
      7yqUMmx259+C37/k8PDdpvmvdeaazISO9b7tjzLE5589Suaq3KlIUW5sLIb8pFHXe0+yLR0jTC9b
      H9BFFNOr3xzHgNUk3iUwogev1lejhCDH37ennxdt1C3R6Z9oavT1xiuq/dUQgRuUcunqzpQnUONh
      uFwyEvFmpCCRtmecgexxxxxxxxxxxxxxxxxxxxDTzNeH+M2iRgcI1RB5D1uR7HGtwpVfehHl35G
      TWLAYZhIVailEs12ErGBzOzXvQIDAQABMA0GCSqGSIb3DQEBCwUAA4IBAQAMa23N3vxdsV7toEdk
      aYLWcaoApbCbe0kBRbsddlXZkpRTbtORMG1wCfSf80ZFcmNibJlB0VUQH/lg4A0jJx900gsFyWbL
      08Fe0TpLVTb+dFImvzlq3SG3D6AFG/ND/6AkXxyOdrU+s22jEgkQRTtdITTdubYqqZS7DzN9ao9r
      KgMPuVrcmcudm0yusg8UU/xunz7fgpt/g2FDsLIk0+ZA1q5UJg9+LZcmIFPBjaJsAdn/bgGCv44n
      3hY+6jGUm2dFuBOgRRXYow35ZsrQ8Bc5UPT3rmZnWr1imjfhdPAxUnbXtEZ1Rp9rPV/PrZGraN61
      GlA9enJCwHnWjJ8Grp0t"
    }
