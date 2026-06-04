/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/charts/procurement-web-app/Chart.yaml:
apiVersion: v2
name: procurement-web-app
description: A Helm chart for Kubernetes

# A chart can be either an 'application' or a 'library' chart.
#
# Application charts are a collection of templates that can be packaged into versioned archives
# to be deployed.
#
# Library charts provide useful utilities or functions for the chart developer. They're included as
# a dependency of application charts to inject those utilities and functions into the rendering
# pipeline. Library charts do not define any templates and therefore cannot be deployed.
type: application

# This is the chart version. This version number should be incremented each time you make changes
# to the chart and its templates, including the app version.
# Versions are expected to follow Semantic Versioning (https://semver.org/)
version: 0.1.0

# This is the version number of the application being deployed. This version number should be
# incremented each time you make changes to the application. Versions are not expected to
# follow Semantic Versioning. They should reflect the version the application is using.
# It is recommended to use it with quotes.
appVersion: "1.0.0"/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/charts/procurement-web-app/values.yaml# Default values for procurement-web-app.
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

affinity: {}/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/values/andromedadev/procurement-web-app.yaml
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

/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/web-app/apps/src/app.pyimport os
import json
import uuid
import base64
import subprocess
import tempfile
import requests
import pandas as pd
import streamlit as st
from dotenv import load_dotenv
from azure.storage.blob import BlobServiceClient
from ui_messages import UIStrings
from ui_feedback import user_error, user_warning, user_info, fatal_user, safe_exception, user_success
from io import BytesIO
from docx import Document

UI = UIStrings()
load_dotenv() 
storage_config = json.loads(os.environ.get("STORAGE_SECRETS", "{}"))
if not storage_config:
    fatal_user(UI.MISSING_CONFIG)

SELDON_INFER_URL = storage_config.get("SELDON_INFER_URL", "").strip()
SELDON_SCOPE = storage_config.get("SELDON_SCOPE", "").strip()

CLIENT_ID = storage_config.get("client_id", "").strip()
CLIENT_SECRET = storage_config.get("client_secret", "").strip()
TENANT_ID = storage_config.get("az_tenant_id", "").strip()

AZ_CONN_STR = storage_config.get("KV_AZURE_STORAGE_CONNECTION_STRING", "").strip()
AZ_INCOMING = storage_config.get("KV_AZURE_STORAGE_CONTAINER_INCOMING", "contractcontainer").strip()
AZ_PROCESSED = storage_config.get("KV_AZURE_STORAGE_CONTAINER_PROCESSED", "outputcontainer").strip()



def docx_bytes_to_pdf_bytes(docx_bytes: bytes) -> bytes:
    with tempfile.TemporaryDirectory() as tmpdir:
        in_path = os.path.join(tmpdir, "input.docx")
        out_dir = tmpdir

        with open(in_path, "wb") as f:
            f.write(docx_bytes)

        lo_profile = os.path.join(tmpdir, "lo_profile")
        os.makedirs(lo_profile, exist_ok=True)

        os.makedirs("/tmp/.cache", exist_ok=True)
        os.makedirs("/tmp/.config", exist_ok=True)
        os.makedirs("/tmp/.run", exist_ok=True)

        env = os.environ.copy()
        env["HOME"] = "/tmp"
        env["XDG_CACHE_HOME"] = "/tmp/.cache"
        env["XDG_CONFIG_HOME"] = "/tmp/.config"
        env["XDG_RUNTIME_DIR"] = "/tmp/.run"
        env["TMPDIR"] = "/tmp"

        user_install = "file:////" + lo_profile.lstrip("/")


        cmd = [
            "soffice",
            "--headless",
            "--nologo",
            "--nolockcheck",
            "--norestore",
            "-env:UserInstallation=" + user_install,
            "--convert-to", "pdf",
            "--outdir", out_dir,
            in_path,
        ]

        p = subprocess.run(
            cmd,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True,
            env=env,
        )

        pdf_path = os.path.join(tmpdir, "input.pdf")

        if not os.path.exists(pdf_path):
            raise RuntimeError(
                "DOCX→PDF conversion failed. "
                f"stdout={p.stdout[:800]} stderr={p.stderr[:800]}"
            )

        with open(pdf_path, "rb") as f:
            return f.read()

        
# AAD TOKEN (client credentials)
def get_aad_token() -> str:
    if not (CLIENT_ID and CLIENT_SECRET and TENANT_ID):
        fatal_user(UI.MISSING_AAD)

    if not SELDON_SCOPE:
        fatal_user(UI.MISSING_SCOPE)

    token_url = f"https://login.microsoftonline.com/{TENANT_ID}/oauth2/v2.0/token"
    data = {
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "grant_type": "client_credentials",
        "scope": SELDON_SCOPE,
    }
    r = requests.post(token_url, data=data, timeout=30)
    if r.status_code != 200:
        safe_exception(RuntimeError(f"Token request failed {r.status_code}: {r.text}"), context="get_aad_token")
        return ""  
    return r.json()["access_token"]

# AZURE BLOB HELPERS
def _get_blob_service() -> BlobServiceClient:
    if not AZ_CONN_STR:
        fatal_user(UI.MISSING_STORAGE_CONN)
    return BlobServiceClient.from_connection_string(AZ_CONN_STR)

def upload_to_blob(container: str, filename: str, file_bytes: bytes) -> str:
    bs = _get_blob_service()
    blob_name = filename
    bc = bs.get_blob_client(container=container, blob=blob_name)
    bc.upload_blob(file_bytes, overwrite=True)
    return blob_name

def download_blob_bytes(container: str, blob_name: str) -> bytes:
    bs = _get_blob_service()
    bc = bs.get_blob_client(container=container, blob=blob_name)
    return bc.download_blob().readall()

# SELDON V2 DECODING
def _decode_candidate(x):
    if isinstance(x, dict):
        return x
    if not isinstance(x, str):
        return x

    s = x.strip()
    if not s:
        return s

    # 1) direct json
    try:
        return json.loads(s)
    except Exception:
        pass

    # 2) base64 -> json (or base64 -> text)
    try:
        raw = base64.b64decode(s, validate=False)
        txt = raw.decode("utf-8", errors="replace").strip()
        try:
            return json.loads(txt)
        except Exception:
            return txt
    except Exception:
        return s

def decode_seldon_v2_response(resp_json: dict) -> dict:
    """
    Seldon V2 often returns:
      {"outputs":[{"name":"status","data":["success"]},
                 {"name":"output","data":["<base64/json>"]}]}

    We merge into a dict.
    """
    outputs = resp_json.get("outputs", [])
    if not isinstance(outputs, list) or not outputs:
        return {"status": "error", "message": f"No outputs. keys={list(resp_json.keys())}"}
    decoded_by_name = {}
    for o in outputs:
        name = o.get("name") or "output"
        data_list = o.get("data") or []
        if isinstance(data_list, list) and data_list:
            decoded_by_name[name] = _decode_candidate(data_list[0])

    # a dict payload if present
    for key in ["output", "result", "response"]:
        if isinstance(decoded_by_name.get(key), dict):
            return decoded_by_name[key]
    merged = {}
    for k, v in decoded_by_name.items():
        if isinstance(v, dict):
            merged.update(v)
        else:
            merged[k] = v
    return merged

# SELDON CALLS
def call_seldon_v2_pd_json(input_dict: dict, timeout_s: int = 600) -> dict:
    """
    Sends a single pd_json payload under BYTES (exactly like your CLI test).
    IMPORTANT: For extract endpoint: only keys allowed by schema!
    """
    if not SELDON_INFER_URL:
        fatal_user(UI.MISSING_SELDON_URL)

    token = get_aad_token()
    payload = {
        "parameters": {"content_type": "pd"},
        "inputs": [
            {
                "name": "input",
                "shape": [1, 1],
                "datatype": "BYTES",
                "parameters": {"content_type": "pd_json"},
                "data": [json.dumps(input_dict, ensure_ascii=False)],
            }
        ],
    }

    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json",
        "Accept": "application/json",
    }

    r = requests.post(SELDON_INFER_URL, headers=headers, json=payload, timeout=timeout_s)
    if r.status_code != 200:
        try:
            body = r.json()
        except Exception:
            body = r.text[:2000]
        #not raise on gateway timeout
        if r.status_code in (502, 503, 504):
            return {"_http_error": r.status_code, "_http_body": body}
        return {"_http_error": r.status_code, "_http_body": body}
    return r.json()

def call_seldon_extract(pdf_blob: str, msg_blob: str, output_blob: str) -> dict:
    row = {"pdf_blob": pdf_blob, "msg_blob": msg_blob, "output_blob": output_blob}
    raw = call_seldon_v2_pd_json(row, timeout_s=600)

    if isinstance(raw, dict) and raw.get("_http_error") in (502, 503, 504):
        return raw

    return decode_seldon_v2_response(raw)

def call_seldon_action(payload: dict, timeout_s: int = 600) -> dict:
    """
    For endpoints that accept action-based payloads (chat/finalize).
    If your deployed model does NOT support these actions, it will return error.
    """
    raw = call_seldon_v2_pd_json(payload, timeout_s=timeout_s)
    return decode_seldon_v2_response(raw)

# ============================================================
# UI HELPERS
# ============================================================
def docx_to_html(doc_bytes: bytes) -> str:
    doc = Document(BytesIO(doc_bytes))
    html = "<div class='doc-preview'>"
    for p in doc.paragraphs:
        text = p.text.strip()
        if text:
            html += f"<p>{text}</p>"
        else:
            html += "<br>"
    html += "</div>"
    return html

HIDDEN_KEYS = {
    "docs_meta", "chunks", "mode", "output_blob", "needs_validation", "case_id",
    "Impacted Schedules", "impacted_schedules", "impacted schedules",
    "_docs_meta", "_chunks", "_mode", "_output_blob", "_needs_validation", "_case_id",
}

def strip_hidden(d: dict) -> dict:
    """Remove keys before showing anything to users."""
    if not isinstance(d, dict):
        return {}
    return {k: v for k, v in d.items() if k not in HIDDEN_KEYS and not k.startswith("_")}

def _is_empty_value(v) -> bool:
    if v is None:
        return True
    s = str(v).strip()
    if s == "":
        return True
    if s.lower() in {"none", "null", "n/a", "-", "n.v.t."}:
        return True
    return False

def _ordered_items(d: dict, preferred: list):
    items, used = [], set()
    for key in preferred:
        if key in d:
            items.append((key, d[key]))
            used.add(key)
    for key, val in d.items():
        if key not in used:
            items.append((key, val))
    return items

def get_section_dict(out: dict, section: str) -> dict:
    """
    Returns a dict for a section like 'summaries' or 'requested_changes'
    from wherever the backend put it: top-level, entities, or final.
    """
    if not isinstance(out, dict):
        return {}

    # 1) preferred: top-level
    v = out.get(section)
    if isinstance(v, dict) and v:
        return v
    # 2) inside entities
    ent = out.get("entities")
    if isinstance(ent, dict):
        v = ent.get(section)
        if isinstance(v, dict) and v:
            return v
    # 3) inside final
    fin = out.get("final")
    if isinstance(fin, dict):
        v = fin.get(section)
        if isinstance(v, dict) and v:
            return v

    return {}

def _is_annex_text_key(k: str) -> bool:
    kl = k.lower()
    return (
        "bijlage" in kl
        or "annex" in kl
        or "nieuw" in kl
        or "updated" in kl
        or "gewijzigd" in kl
        or "samenvatting" in kl
        or "summary" in kl
        or "wijzigingsplan" in kl
    )


# PAGE CONFIG + STYLING
st.set_page_config(page_title="Procurement Web App", layout="wide", initial_sidebar_state="expanded")

st.markdown(
    """
<style>
[data-testid="stHeader"] { background: #FFF4EA !important; height: 0px !important; min-height: 0px !important; }
[data-testid="stHeader"]::after { content: none !important; }
section.main { padding-top: 0rem !important; }
[data-testid="stSidebar"][aria-expanded="true"] { width: 220px; }
[data-testid="stSidebar"][aria-expanded="false"] { width: 220px; margin-left: -220px; }
html, body, .stApp { font-family: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, "Roboto", sans-serif; }
.stApp { background-color: #FFF4EA; }
.stButton button { background-color: #FF6600 !important; color: white !important; border-radius: 6px;
    padding: 0.5em 1.2em; font-weight: 600; border: none; }
.stButton button:hover { background-color: #E65C00 !important; }
[data-testid="stSidebar"] { background-color: #FFF4EA !important; border-right: 1px solid #E0E0E0; }
.sidebar-title { font-size: 14px; font-weight: bold; margin-top: 1rem; margin-bottom: 0.3rem; }
.doc-preview { background-color: #FFFFFF; padding: 18px; border-radius: 10px; border: 1px solid #D0D4DA;
    height: 550px; overflow-y: auto; color: #222; font-family: Calibri, Arial, sans-serif; line-height: 1.4;
    box-shadow: 0 4px 10px rgba(15, 23, 42, 0.08); }
.step-pill { display: inline-block; padding: 4px 10px; border-radius: 999px; font-size: 11px; font-weight: 600; margin-right: 8px; }
.step-pill-active { background-color: #FF6600; color: #fff; }
.step-pill-inactive { background-color: #E5E7EB; color: #4B5563; }
.metric-card { background-color: #FFFFFF; border-radius: 10px; border: 1px solid #E5E7EB; padding: 12px 14px;
    box-shadow: 0 2px 4px rgba(15, 23, 42, 0.04); }
.metric-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.04em; color: #6B7280; }
.metric-value { font-size: 14px; font-weight: 600; color: #111827; }
/* Make progress bar orange (NN style) */
div[data-testid="stProgressBar"] > div > div > div {
    background-color: #FF6600 !important;
}

</style>
""",
    unsafe_allow_html=True,
)

# SIDEBAR
base_dir = os.path.dirname(__file__)
logo_path = os.path.join(base_dir, "assets", "logo_nn-pos-rgb.svg")
if os.path.exists(logo_path):
    st.sidebar.image(logo_path, use_column_width=True)
    st.sidebar.markdown("<br>", unsafe_allow_html=True)

st.sidebar.markdown("<div class='sidebar-title'>About Procurement AI</div>", unsafe_allow_html=True)
st.sidebar.info("AI-powered tools for contract amendments and procurement workflows.")

st.sidebar.markdown("<div class='sidebar-title'>Navigation</div>", unsafe_allow_html=True)
menu = st.sidebar.radio(
    "Select a page:",
    ["Home", "Contract Amendment Generator", "Work Order Generator (Coming Soon)"],
    label_visibility="collapsed",
)

st.sidebar.markdown("<div class='sidebar-title'>Guidelines</div>", unsafe_allow_html=True)
st.sidebar.success("Ensure uploads follow NN data privacy and security policies.")

# SESSION STATE
def _ensure_state():
    defaults = {
        "stage": "upload",
        "entities": None,
        "edited": None,
        "bundle": None,
        "case_id": None,
        "lang": "nl",
        "generated_pdf": None,
        "generated_docx": None,
        "file_names": {"pdf": None, "msg": None, "previous": None, "output_docx": None, "output_pdf": None},
    }
    for k, v in defaults.items():
        if k not in st.session_state:
            st.session_state[k] = v

_ensure_state()

def reset_flow():
    for k in ["stage", "entities", "edited", "bundle", "case_id", "generated_pdf", "generated_docx"]:
        st.session_state[k] = None
    st.session_state.stage = "upload"
    st.session_state.lang = "nl"
    st.session_state.file_names = {"pdf": None, "msg": None, "previous": None}
# ===========
# HOME PAGE
# ===========
if menu == "Home":
    st.title("Procurement Centralized Web Application")
    st.caption("Your single access point for NN Procurement AI tools.")
    st.markdown("---")

    img_path = os.path.join(base_dir, "assets", "10.jpg")
    if os.path.exists(img_path):
        with open(img_path, "rb") as f:
            data = f.read()
        b64 = base64.b64encode(data).decode()
        banner_height_px = 440
        st.markdown(
            f"""
            <div style="width:100%; height:{banner_height_px}px; overflow:hidden; border-radius:12px;">
                <img src="data:image/webp;base64,{b64}"
                    style="width:100%; height:100%; object-fit:cover; object-position:right center; display:block;">
            </div>
            """,
            unsafe_allow_html=True,
        )

    st.markdown(
        """
    <div style="display:flex; align-items:center; gap:8px; margin-top:1rem; font-weight:700; font-size:1.2rem;">
    <span>What you can do here</span>
    </div>
    """,
        unsafe_allow_html=True,
    )
    st.markdown(
        """
    - Generate contract amendments automatically
    - Review and adjust extracted contract metadata
    - Preview the generated amendment document
    - (Soon) Generate Work Orders
    """
    )

elif menu == "Work Order Generator (Coming Soon)":
    st.title("Work Order Generator")
    st.caption("This module is under construction.")
    st.markdown("---")
    st.info("Coming soon.")

# =============================
# CONTRACT AMENDMENT GENERATOR
# =============================
elif menu == "Contract Amendment Generator":
    st.title("Contract Amendment Generator")
    st.caption("Step-by-step: Upload → Extract → Edit → Generate → Preview & Download")
    st.markdown("---")
    # STEP 1 UPLOAD 
    if st.session_state.stage == "upload":
        st.markdown(
            """
<span class="step-pill step-pill-active">STEP 1</span>
<span class="step-pill step-pill-inactive">STEP 2</span>
<span class="step-pill step-pill-inactive">STEP 3</span>
**Upload your source files**
""",
            unsafe_allow_html=True,
        )

        st.write(UI.UPLOAD_HINT)

        use_previous = st.checkbox(
            "I have a previous amendment version (upload it too)",
            help="If enabled, upload previous amendment + original contract + email (.msg).",
        )

        col1, col2 = st.columns(2)
        uploaded_pdf = col1.file_uploader("📑 Contract PDF", type=["pdf"])
        uploaded_msg = col2.file_uploader("📧 Email (.msg)", type=["msg"])

        uploaded_prev = None
        if use_previous:
            uploaded_prev = st.file_uploader("📑 Previous Amendment (PDF/DOCX)", type=["pdf", "docx"])

        colA, colB, _ = st.columns([1, 1, 4])

        if colA.button("🔍 Extract Entities"):
            try:
                
                # 0) Validate inputs
                if not uploaded_pdf or not uploaded_msg:
                    fatal_user(UI.NEED_PDF_MSG)

                if use_previous and not uploaded_prev:
                    fatal_user(UI.NEED_PREV)
                # 1) UI widgets
                status = st.empty()
                progress = st.progress(0)

                # 2) Upload to Blob
                status.info(UI.UPLOAD_STEP)  
                progress.progress(20)

                pdf_blob = upload_to_blob(AZ_INCOMING, uploaded_pdf.name, uploaded_pdf.getvalue())
                msg_blob = upload_to_blob(AZ_INCOMING, uploaded_msg.name, uploaded_msg.getvalue())

                if use_previous and uploaded_prev:
                    _ = upload_to_blob(AZ_INCOMING, uploaded_prev.name, uploaded_prev.getvalue())

                progress.progress(50)

                # 3) Call Seldon
                status.info(UI.INFER_STEP)  
                case_id = str(uuid.uuid4())

                output_docx_blob = f"cases/{case_id}/Updated_Amendment_{case_id}.docx"
                output_pdf_blob  = f"cases/{case_id}/Updated_Amendment_{case_id}.pdf"
                # Store for Generate button
                st.session_state.file_names["pdf"] = pdf_blob
                st.session_state.file_names["msg"] = msg_blob
                st.session_state.file_names["output_docx"] = output_docx_blob
                st.session_state.file_names["output_pdf"]  = output_pdf_blob

                out = call_seldon_extract(pdf_blob, msg_blob, output_docx_blob)

                progress.progress(90)
                status.success(UI.DONE_OK)  
                progress.progress(100)

                # 4) Gateway timeout -> poll Blob for output DOCX
                if isinstance(out, dict) and out.get("_http_error") in (502, 503, 504):
                    user_warning(UI.GATEWAY_TIMEOUT_WARNING)  

                    status.info(UI.POLLING_INFO)  
                    progress.progress(95)

                    bs = _get_blob_service()
                    bc = bs.get_blob_client(container=AZ_PROCESSED, blob=output_docx_blob)

                    import time
                    found = False
                    last_err = None

                    for _ in range(60): 
                        try:
                            if bc.exists():
                                found = True
                                break
                        except Exception as e:
                            last_err = str(e)
                        time.sleep(3)

                    if not found:
                        user_error(UI.OUTPUT_NOT_FOUND)
                        if last_err:
                            safe_exception(RuntimeError(f"Polling failed: {last_err}"), context="poll_output_blob")
                        st.stop()

                    user_success(UI.OUTPUT_FOUND)

                    # docx-only mode (entities not returned due to timeout)
                    st.session_state.bundle = {
                        "status": "success",
                        "message": "Completed (via polling)",
                        "output_blob": output_docx_blob,
                    }
                    st.session_state.entities = {"_note": UI.DOCX_ONLY_NOTE}
                    st.session_state.edited = dict(st.session_state.entities)
                    st.session_state.lang = "nl"
                    st.session_state.case_id = case_id
                    st.session_state.stage = "review"
                    st.rerun()

                if not isinstance(out, dict) or out.get("status") != "success":
                    safe_exception(RuntimeError(f"Extract failed payload: {out}"), context="extract_call")
                    st.stop()

                entities = out.get("entities")
                if not isinstance(entities, dict) or not entities:
                    # fallback: model returns flat dict at top-level
                    entities = {k: v for k, v in out.items() if k not in {"status", "message"}}

                if not isinstance(entities, dict) or not entities:
                    safe_exception(RuntimeError(f"No entities returned. Payload: {out}"), context="extract_entities")
                    st.stop()

                # save + move to review
                st.session_state.bundle = out
                st.session_state.entities = entities
                st.session_state.edited = dict(entities)
                st.session_state.lang = out.get("_lang") or entities.get("_lang") or "nl"
                st.session_state.case_id = out.get("case_id") or case_id
                st.session_state.stage = "review"
                st.rerun()

            except Exception as e:
                safe_exception(e, context="Extract button")

        if colB.button("↩️ Reset"):
            reset_flow()
            st.rerun()

    # ---------- STEP 2 REVIEW ----------
    if st.session_state.stage == "review" and st.session_state.entities:
        st.markdown(
            """
<span class="step-pill step-pill-active">STEP 1</span>
<span class="step-pill step-pill-active">STEP 2</span>
<span class="step-pill step-pill-inactive">STEP 3</span>
**Review, validate, and generate the amendment**
""",
            unsafe_allow_html=True,
        )

        entities = st.session_state.edited or st.session_state.entities
        bundle = st.session_state.bundle or {}

        col1, col2, col3 = st.columns(3)
        with col1:
            st.markdown('<div class="metric-card">', unsafe_allow_html=True)
            st.markdown('<div class="metric-label">CONTRACT NUMBER</div>', unsafe_allow_html=True)
            val = entities.get("Contractnummer") or entities.get("Contract Number") or "—"
            st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
            st.markdown("</div>", unsafe_allow_html=True)

        with col2:
            st.markdown('<div class="metric-card">', unsafe_allow_html=True)
            st.markdown('<div class="metric-label">TITLE</div>', unsafe_allow_html=True)
            val = entities.get("Titel Overeenkomst") or entities.get("Agreement Title") or "—"
            st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
            st.markdown("</div>", unsafe_allow_html=True)

        with col3:
            st.markdown('<div class="metric-card">', unsafe_allow_html=True)
            st.markdown('<div class="metric-label">TERM</div>', unsafe_allow_html=True)
            start = entities.get("Startdatum") or entities.get("Start Date") or "?"
            end = entities.get("Einddatum") or entities.get("End Date") or "?"
            st.markdown(f'<div class="metric-value">{start} → {end}</div>', unsafe_allow_html=True)
            st.markdown("</div>", unsafe_allow_html=True)

        st.markdown("---")

        # Summaries (use backend output)
        st.subheader("📘 Contract overview & Summary")

        summaries = get_section_dict(bundle, "summaries")
        if not summaries:
            # fallback if backend flattens summary keys into entities
            summaries = {k: v for k, v in entities.items() if "samenvatting" in k.lower() or "summary" in k.lower()}

        preferred_overview_order = [
            "Bijlage Algemene Samenvatting",
            "Bijlage Financieel Samenvatting",
            "General Summary",
            "Financial Summary",
        ]

        summary_items = _ordered_items(summaries, preferred_overview_order)

        if not summary_items:
            st.info("No contract summaries detected.")
        else:
            with st.expander("📄 View contract summaries", expanded=False):
                for field, text in summary_items:
                    if not _is_empty_value(text):
                        st.markdown(f"**📘 {field}**")
                        if isinstance(text, (dict, list)):
                            st.json(text)
                        else:
                            st.write(text)
                        st.markdown("---")

        # Requested changes (use backend output)
        st.subheader("📝 Requested changes from the email (per annex)")

        requested_changes = get_section_dict(bundle, "requested_changes")
        if not requested_changes:
            # fallback if backend flattens changed keys into entities
            requested_changes = {k: v for k, v in entities.items() if "gewijzigd" in k.lower() or "changed" in k.lower()}

        preferred_change_order = [
            "Bijlage Financieel Pricing Gewijzigd",
            "Bijlage Financieel Implementatie Gewijzigd",
            "Bijlage Financieel Facturering Gewijzigd",
            "Bijlage Financieel Indexatie Gewijzigd",
            "Bijlage Governance & Communicatie Gewijzigd",
            "Gewijzigde Bijlagen",
            "Schedule Finance Pricing Changed",
            "Schedule Finance Implementation Changed",
            "Schedule Finance Billing Changed",
            "Schedule Finance Indexation Changed",
            "Schedule Governance & Communication Changed",
        ]

        change_items = _ordered_items(requested_changes, preferred_change_order)

        if not change_items:
            st.info("No requested changes detected in the email.")
        else:
            with st.expander("📄 View Email-Requested Contract Changes (Annexes)", expanded=False):
                for field, text in change_items:
                    if not _is_empty_value(text):
                        st.markdown(f"**📘 {field}**")
                        if isinstance(text, (dict, list)):
                            st.json(text)
                        else:
                            st.write(text)
                        st.markdown("---")

        st.markdown("---")

        st.subheader("💬 Ask a question about the documents")

        user_info(UI.CHAT_DISABLED)

        q = st.text_input("Your question", placeholder="E.g., Did they ask about extending the contract term?")

        if st.button("Ask"):
            st.warning("Chat is disabled at the moment. It will be re-enabled soon.")


        st.subheader("✅ Validate Template Placeholders")
        st.caption("Confirm values or edit them below before generating the amendment.")

        confirm = st.radio(
            "Are these extracted values correct for the amendment template?",
            ["✅ Yes – everything is correct", "✏️ No – review and edit"],
            index=1,
        )

        # Use the SAME summaries/requested_changes dicts for exclusion
        summaries_for_exclusion = summaries if isinstance(summaries, dict) else {}
        requested_for_exclusion = requested_changes if isinstance(requested_changes, dict) else {}
        excluded_keys = set(summaries_for_exclusion.keys()) | set(requested_for_exclusion.keys())

        core_entities = {
            k: v
            for k, v in entities.items()
            if k not in excluded_keys
            and k not in HIDDEN_KEYS
            and not k.startswith("_")
            and not _is_empty_value(v)
            and not _is_annex_text_key(k)
        }

        with st.expander("Advanced table view of editable fields", expanded=False):
            df_all = pd.DataFrame([(k, v) for k, v in core_entities.items()], columns=["Field", "Value"])
            df_edit = st.data_editor(df_all, use_container_width=True, key="core_table_editor")

            edited_core = {}
            for _, row in df_edit.iterrows():
                field = row["Field"]
                if field in core_entities:
                    edited_core[field] = row["Value"]

            merged = dict(entities)
            merged.update(edited_core)
            st.session_state.edited = merged
            entities = merged

        if confirm.startswith("✏️"):
            st.subheader("2️⃣ Edit selected fields")
            all_fields = list(core_entities.keys())
            selected = st.multiselect("Select fields", options=all_fields, default=[])

            if selected:
                with st.form("edit_form"):
                    updates = {}
                    for field in selected:
                        updates[field] = st.text_input(field, str(entities.get(field, "")))
                    if st.form_submit_button("Apply"):
                        for k, v in updates.items():
                            st.session_state.edited[k] = v
                        st.success("Updated.")
                        entities = st.session_state.edited

        st.markdown("---")
        # GENERATE (front-end: fetch file from Blob)
        # ----------------------------
        st.subheader("3️⃣ Generate and review amendment")
        colA, colB = st.columns(2)

        if colA.button("📄 Generate Amendment"):
            with st.spinner("Fetching generated amendment from Azure Blob…"):

                output_pdf_blob = st.session_state.file_names.get("output_pdf", "")
                output_docx_blob = st.session_state.file_names.get("output_docx", "")

                if not output_pdf_blob and not output_docx_blob:
                    fatal_user(UI.MISSING_OUTPUT_BLOB)

                # Try PDF first (preferred)
                pdf_bytes = None
                if output_pdf_blob:
                    try:
                        pdf_bytes = download_blob_bytes(AZ_PROCESSED, output_pdf_blob)
                    except Exception:
                        pdf_bytes = None

                if pdf_bytes:
                    st.session_state.generated_pdf = pdf_bytes
                    if output_docx_blob:
                        try:
                            st.session_state.generated_docx = download_blob_bytes(AZ_PROCESSED, output_docx_blob)
                        except Exception:
                            st.session_state.generated_docx = None

                    user_success(UI.PDF_READY)
                else:
                    # Fallback to DOCX if PDF not available
                    try:
                        docx_bytes = download_blob_bytes(AZ_PROCESSED, output_docx_blob)
                    except Exception as e:
                        safe_exception(e, context="download_output_docx")

                    st.session_state.generated_docx = docx_bytes

                    try:
                        pdf_bytes = docx_bytes_to_pdf_bytes(docx_bytes)
                        st.session_state.generated_pdf = pdf_bytes
                        user_success(UI.PDF_CREATED_FROM_DOCX)
                    except Exception as e:
                        st.session_state.generated_pdf = None
                        user_warning(UI.DOCX_TO_PDF_FAILED)
                        st.caption(str(e))

        if colB.button("↩️ Start over"):
            reset_flow()
            st.rerun()
    # ---------- PREVIEW + DOWNLOAD ----------
    pdf_bytes = st.session_state.get("generated_pdf")
    docx_bytes = st.session_state.get("generated_docx")

    if pdf_bytes:
        st.markdown(UI.PREVIEW_TITLE)

        b64 = base64.b64encode(pdf_bytes).decode("utf-8")
        st.markdown(
            f"""
            <iframe
                src="data:application/pdf;base64,{b64}"
                width="100%"
                height="900"
                style="border: 1px solid #D0D4DA; border-radius: 10px;"
            ></iframe>
            """,
            unsafe_allow_html=True,
        )

        st.download_button(
            "📥 Download Contract Amendment (PDF)",
            data=pdf_bytes,
            file_name="contract_amendment.pdf",
            mime="application/pdf",
        )

        if docx_bytes:
            st.download_button(
                "📥 Download Contract Amendment (Word)",
                data=docx_bytes,
                file_name="contract_amendment.docx",
                mime="application/vnd.openxmlformats-officedocument.wordprocessingml.document",
            )

    elif docx_bytes:
        user_info(UI.PDF_PREVIEW_NOT_AVAILABLE)
        st.download_button(
            "📥 Download Contract Amendment (Word)",
            data=docx_bytes,
            file_name="contract_amendment.docx",
            mime="application/vnd.openxmlformats-officedocument.wordprocessingml.document",
        )


/Users/QX12MD/Desktop/andromeda-web-app/procurement-web-app/helm/charts/procurement-web-app/templates/service.yamlapiVersion: v1
kind: Service
metadata:
  name: {{ include "procurement-web-app.fullname" . }}
  labels:
    {{- include "procurement-web-app.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
      name: http
  selector:
    {{- include "procurement-web-app.selectorLabels" . | nindent 4 }}
