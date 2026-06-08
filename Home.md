ingress.yaml
{{- if .Values.ingress.enabled -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "procurement-web-app.fullname" . }}
  labels:
    {{- include "procurement-web-app.labels" . | nindent 4 }}
  {{- $annotations := dict }}
  {{- with .Values.ingress.annotations }}
  {{- $annotations = merge $annotations . }}
  {{- end }}
  {{- if and .Values.ingress.authGateway .Values.ingress.authGateway.enabled }}
  {{- with .Values.ingress.authGateway.annotations }}
  {{- $annotations = merge $annotations . }}
  {{- end }}
  {{- end }}
  {{- with $annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  {{- with .Values.ingress.className }}
  ingressClassName: {{ . }}
  {{- end }}
  {{- if .Values.ingress.tls }}
  tls:
    {{- range .Values.ingress.tls }}
    - hosts:
        {{- range .hosts }}
        - {{ . | quote }}
        {{- end }}
      secretName: {{ .secretName }}
    {{- end }}
  {{- end }}
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            {{- with .pathType }}
            pathType: {{ . }}
            {{- end }}
            backend:
              service:
                name: {{ include "procurement-web-app.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
          {{- end }}
    {{- end }}
{{- end }}
values.yaml
# Default values for procurement-web-app.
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
  authGateway:
    enabled: false
    annotations: {}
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
/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/values/andromedadev

# Default values for procurement-web-app.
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
  authGateway:
    enabled: true
    annotations:
      # Replace these URLs with your platform auth gateway endpoints.
      # This top-layer auth performs SSO challenge before Streamlit is reached.
      nginx.ingress.kubernetes.io/auth-url: "https://<auth-gateway-host>/oauth2/auth"
      nginx.ingress.kubernetes.io/auth-signin: "https://<auth-gateway-host>/oauth2/start?rd=$escaped_request_uri"
      # Forward identity headers expected by app.py.
      nginx.ingress.kubernetes.io/auth-response-headers: "x-forwarded-email,x-forwarded-user,x-forwarded-groups,x-auth-request-email,x-auth-request-user,x-auth-request-groups"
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


/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/pipelines/azure-pipeline.yaml
variables:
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


/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/charts/procurement-web-app/templates/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "procurement-web-app.fullname" . }}
  labels:
    {{- include "procurement-web-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "procurement-web-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "procurement-web-app.labels" . | nindent 8 }}
        {{- with .Values.podLabels }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "procurement-web-app.serviceAccountName" . }}
      {{- with .Values.podSecurityContext }}
      securityContext:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}
          {{- with .Values.securityContext }}
          securityContext:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}

          env:
            - name: STORAGE_SECRETS
              valueFrom:
                secretKeyRef:
                  name: procurement-web-app-storage-secret
                  key: STORAGE_SECRETS

            - name: HOME
              value: /tmp
            - name: XDG_CACHE_HOME
              value: /tmp/.cache
            - name: XDG_CONFIG_HOME
              value: /tmp/.config
            - name: XDG_RUNTIME_DIR
              value: /tmp/.run
            - name: TMPDIR
              value: /tmp
            - name: GSETTINGS_BACKEND
              value: memory
            - name: DBUS_SESSION_BUS_ADDRESS
              value: /dev/null

            {{- if .Values.envFrom }}
            {{- range .Values.envFrom }}
            {{- if .secretRef }}
            - name: {{ .secretRef.secretName | default "SECRET" }}
              valueFrom:
                secretKeyRef:
                  name: {{ .secretRef.name }}
                  key: {{ .secretRef.key | default "secret-value" }}
            {{- end }}
            {{- end }}
            {{- end }}

          envFrom:
            {{- if and .Values.configMap .Values.configMap.enabled }}
            - configMapRef:
                name: {{ include "procurement-web-app.fullname" . }}-config
            {{- end }}

          ports:
            - name: http
              containerPort: {{ .Values.containerPort | default 8501 }}
              protocol: TCP

          {{- with .Values.startupProbe }}
          startupProbe:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          {{- with .Values.livenessProbe }}
          livenessProbe:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          {{- with .Values.readinessProbe }}
          readinessProbe:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          {{- with .Values.volumeMounts }}
          volumeMounts:
            {{- toYaml . | nindent 12 }}
          {{- end }}

      {{- with .Values.volumes }}
      volumes:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
