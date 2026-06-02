helm> charts> procurement web application
 Default values for procurement-web-app.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

# This will set the replicaset count more information can be found here: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/
replicaCount: 1

# This sets the container image more information can be found here: https://kubernetes.io/docs/concepts/containers/images/
image:
  repository: procurement-web-app.artifactory.insim.biz/procurement_web_app
  # This sets the pull policy for images.
  pullPolicy: Always
  # Overrides the image tag whose default is the chart appVersion.
  tag: ""

# This is for the secrets for pulling an image from a private repository more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/
imagePullSecrets:
- name: k8s-regcred
# This is to override the chart name.
nameOverride: ""
fullnameOverride: ""

# This section builds out the service account more information can be found here: https://kubernetes.io/docs/concepts/security/service-accounts/
serviceAccount:
  # Specifies whether a service account should be created
  create: true
  # Automatically mount a ServiceAccount's API credentials?
  automount: true
  # Annotations to add to the service account
  annotations: {}
  # The name of the service account to use.
  # If not set and create is true, a name is generated using the fullname template
  name: ""

# This is for setting Kubernetes Annotations to a Pod.
# For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/
podAnnotations: {}
# This is for setting Kubernetes Labels to a Pod.
# For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
podLabels: {}

podSecurityContext: {}
  # fsGroup: 2000

securityContext: {}
  # capabilities:
  #   drop:
  #   - ALL
  # readOnlyRootFilesystem: true
  # runAsNonRoot: true
  # runAsUser: 1000

# This is for setting up a service more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/
service:
  # This sets the service type more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types
  type: ClusterIP
  # This sets the ports more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports
  port: 80

# This block is for setting up the ingress for more information can be found here: https://kubernetes.io/docs/concepts/services-networking/ingress/
ingress:
  enabled: false
  className: ""
  annotations: {}
    # kubernetes.io/ingress.class: nginx
    # kubernetes.io/tls-acme: "true"
  hosts:
    - host: chart-example.local
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls: []
  #  - secretName: chart-example-tls
  #    hosts:
  #      - chart-example.local

resources:
  # We usually recommend not to specify default resources and to leave this as a conscious
  # choice for the user. This also increases chances charts run on environments with little
  # resources, such as Minikube. If you do want to specify resources, uncomment the following
  # lines, adjust them as necessary, and remove the curly braces after 'resources:'.
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 10m
    memory: 64Mi

# This is to setup the liveness and readiness probes more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
livenessProbe:
  httpGet:
    path: /health
    port: http
readinessProbe:
  httpGet:
    path: /health
    port: http

# This section is for setting up autoscaling more information can be found here: https://kubernetes.io/docs/concepts/workloads/autoscaling/
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
  # targetMemoryUtilizationPercentage: 80

# Additional volumes on the output Deployment definition.
volumes: []
# - name: foo
#   secret:
#     secretName: mysecret
#     optional: false

# Additional volumeMounts on the output Deployment definition.
volumeMounts: []
# - name: foo
#   mountPath: "/etc/foo"
#   readOnly: true

nodeSelector:
  kubernetes.io/arch: amd64

tolerations: []

affinity: {}


values> yamlDefault values for procurement-web-app.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

# This sets the container image more information can be found here: https://kubernetes.io/docs/concepts/containers/images/
image:
  repository: procurement-web-app.artifactory.insim.biz/procurement_web_app
  # This sets the pull policy for images.
  pullPolicy: Always
  # Overrides the image tag whose default is the chart appVersion.
  tag: "1.0.0"

# This is for setting up a service more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/
service:
  # This sets the service type more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types
  type: ClusterIP
  # This sets the ports more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports
  port: 8080

containerPort: 8501
# This block is for setting up the ingress for more information can be found here: https://kubernetes.io/docs/concepts/services-networking/ingress/
ingress:
  enabled: true
  classname: ""
  annotations:
    alb.ingress.kubernetes.io/inbound-cidrs: "100.64.0.0/16,10.0.0.0/8"
    alb.ingress.kubernetes.io/group.name: procurement-web-app-procurement-app
    alb.ingress.kubernetes.io/target-type: 'ip' #required for Warning FailedDeployModel 0s (x10 over 9s) ingress Failed deploy model due to InvalidParameter: 1 validation error(s) found. - minimum field value of 1, CreateTargetGroupInput.Port.
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/actions.ssl-redirect: '{"Type": "redirect", "RedirectConfig": { "Protocol": "HTTPS", "Port": "443", "StatusCode": "HTTP_301"}}'
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/healthcheck-path: /
    alb.ingress.kubernetes.io/healthcheck-port: "8501"
  hosts:
    - host: procurement-web-app-procurement-app.andromeda-d.andromeda-d-k8s.nn-cloud.net
      paths:
        - path: /
          pathType: Prefix
  tls: []
  #  - secretName: chart-example-tls
  #    hosts:
  #      - chart-example.local

resources:
  # We usually recommend not to specify default resources and to leave this as a conscious
  # choice for the user. This also increases chances charts run on environments with little
  # resources, such as Minikube. If you do want to specify resources, uncomment the following
  # lines, adjust them as necessary, and remove the curly braces after 'resources:'.
  limits:
    cpu: 1000m
    memory: 1024Mi
  requests:
    cpu: 250m
    memory: 512Mi

# This is to setup the liveness and readiness probes more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
livenessProbe:
  httpGet:
    path: /
    port: http
readinessProbe:
  httpGet:
    path: /
    port: http

# This section is for setting up autoscaling more information can be found here: https://kubernetes.io/docs/concepts/workloads/autoscaling/
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
  # targetMemoryUtilizationPercentage: 80

# Additional volumes on the output Deployment definition.
volumes: []
# - name: foo
#   secret:
#     secretName: mysecret
#     optional: false

# Additional volumeMounts on the output Deployment definition.
volumeMounts: []
# - name: foo
#   mountPath: "/etc/foo"
#   readOnly: true

nodeSelector:
  kubernetes.io/arch: amd64

tolerations: []

affinity: {}

imagePullSecrets:
- name: k8s-regcred


pipelinevariables:
  - group: procurement-web-app
  - name: IMAGE_TAG
    value: '1.0.0'
  - name: DOCKER_REPO
    value: 'procurement-web-app.artifactory.insim.biz'
 
stages:
  - stage: Containers
    jobs:
      - job: procurement_web_app
        pool:
          name: cdaas-managed-agentpool
          demands:
            - docker
        steps:
          # Authenticate to nn-docker-remote
          - task: Docker@2
            displayName: Docker Login
            inputs:
              containerRegistry: 'nn-docker'
              command: 'login'
          # Authenticate to cio-hof-docker
          - task: Docker@2
            inputs:
              containerRegistry: 'procurement-web-app-docker'
              command: 'login'
          - task: Bash@3
            displayName: 'Create pip.conf for Docker build'
            inputs:
              targetType: 'inline'
              script: |
                # Create pip configuration file inside Docker build context
                mkdir -p web-app/apps/pip_config
                cat > web-app/apps/pip_config/pip.conf << EOF
                [global]
                index-url = https://$(KV-ARTIFACTORY-NPA):$(KV-ARTIFACTORY-TOKEN)@artifactory.insim.biz/artifactory/api/pypi/nn-pypi/simple
                trusted-host = artifactory.insim.biz
                EOF
                echo "Created pip.conf file for Docker build"
          - task: nn-cdaas-docker-buildkit@0
            displayName: NN CDaaS Docker Buildkit
            inputs:
              jfrogPlatformConnection: 'jfrog-platform' # JFrog Platform V2 connection (Available via JFrog extension)
              dockerImageName: 'procurement_web_app:$(IMAGE_TAG)'
              dockerRepositoryName: '$(DOCKER_REPO)'
              dockerFilePath: 'web-app/apps'
          # Authenticate to nn-docker-remote
          - task: Docker@2
            displayName: Docker Login
            inputs:
              containerRegistry: 'nn-docker'
              command: 'logout'
          # Authenticate to cio-hof-docker
          - task: Docker@2
            inputs:
              containerRegistry: 'procurement-web-app-docker'
              command: 'logout'

  - stage: AndromedaLaunch
    dependsOn: Containers
    jobs:
      - job: launchHelm
        pool:
          name: cdaas-managed-agentpool
          demands:
            - base-image
        steps:
        - task: SetupAndromedaCLI@0
        - task: AndromedaLogin@0
          inputs:
            andromedaConnection: 'andormeda-procurement'
            workspace: 'procurement-app'
            environment: 'dev'
        - script: |
            andromeda version
            helm template procurement-web-app helm/charts/procurement-web-app --values helm/values/andromedadev/procurement-web-app.yaml | andromeda app deploy procurement-web-app -f -




adding secretUsing Azure Portal:

In Azure Portal, navigate to your Key Vault
Go to Access policies in the left menu
Click + Create
In the Permissions tab:
Secret permissions: Select Get and List
Leave Key and Certificate permissions empty (unless needed)
Click Next
In the Principal tab:
Search for your Service Principal by name (from Step 1)
Select it from the results
Click Next, skip Application (optional)
Click Review + create and then Create
Least Privilege: Only grant Get and List permissions for secrets. Avoid granting Set, Delete, or Purge permissions to read-only service accounts.

Step 4: Create SecretStore in Andromeda

Now create the SecretStore resource using the Andromeda CLI.


andromeda secretstore create azure-kv --type azure \
  --azure-tenant-id "fed95e69-8d73-43fe-affb-a7d85ede36fb" \
  --azure-vault-url "https://YOUR_VAULT_NAME.vault.azure.net/" \
  --azure-client-id "YOUR_CLIENT_ID" \
  --azure-client-secret "YOUR_CLIENT_SECRET" \
  --workspace my-workspace --env prd
Replace the following:

--azure-tenant-id - NN tenant ID (use the value shown above)
--azure-vault-url - Your Key Vault URI
--azure-client-id - Application (client) ID from Step 2
--azure-client-secret - Client secret value from Step 2
--workspace - Your Andromeda workspace name
--env - Your environment (dev, tst, acc, prd)
Environment Note: You can either use the --env flag with each command, or set a default environment with andromeda config set-env <env>. If you've already set a default environment, you can omit the --env flag from commands.

Step 5: Verify the Setup

Check that your SecretStore is ready:


andromeda secretstore list --workspace my-workspace --env prd
You should see your azure-kv store with a Ready status.

If the status is NotReady, check the logs:


kubectl get secretstore azure-kv -n YOUR_NAMESPACE -o yaml
Testing Secret Synchronization[¶](https://zelda.nn-group.com/docs/container-platform/andromeda/cli-reference/secrets/#testing-secret-synchronization_1)

Once your SecretStore is ready, test it by creating an ExternalSecret:


apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: test-secret
  namespace: YOUR_NAMESPACE
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-kv
    kind: SecretStore
  target:
    name: test-secret
    creationPolicy: Owner
  data:
  - secretKey: db-password
    remoteRef:
      key: database-password    # Name of secret in Azure Key Vault
Apply and verify:


kubectl apply -f test-secret.yaml
kubectl get externalsecret test-secret -n YOUR_NAMESPACE
kubectl get secret test-secret -n YOUR_NAMESPACE