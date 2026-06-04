Yes — you should update the **same secret**:

```text
procurement-web-app-storage-secret
```

Because your app already reads from this secret through:

```python
os.environ.get("STORAGE_SECRETS")
```

So you do **not** need a new secret name.

Since your YAML already has:

```yaml
metadata:
  name: procurement-web-app-storage-secret
  namespace: procurement-app
```

you can simply apply it. Kubernetes will **update the existing secret**.

Run:

```bash
kubectl apply -f /Users/QX12MD/Desktop/sso-auth-secrets.yaml
```

Then check it updated:

```bash
kubectl get secret procurement-web-app-storage-secret -n procurement-app
```

Then restart the app:

```bash
kubectl rollout restart deployment procurement-web-app -n procurement-app
```

If that deployment name is wrong, first run:

```bash
kubectl get deployments -n procurement-app
```

Then restart the correct deployment name.

So the answer is:

```text
Use the same secret name: procurement-web-app-storage-secret
Apply the YAML
Restart the deployment
```

But before applying, make sure `SAML_IDP_CERT` is not empty.
