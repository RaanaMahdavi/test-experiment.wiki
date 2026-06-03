volumes:
  - name: streamlit-auth-secrets
    secret:
      secretName: streamlit-auth-secrets

volumeMounts:
  - name: streamlit-auth-secrets
    mountPath: /app/.streamlit/secrets.toml
    subPath: secrets.toml
    readOnly: true