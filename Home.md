(base) QX12MD@MPCE-MBP-CL9QNQGH7G Desktop % kubectl get secrets -n procurement-app        
NAME                                                TYPE                                  DATA   AGE
argo-workflows-namespace-rw.service-account-token   kubernetes.io/service-account-token   3      23d
crossplane-provider-helm.service-account-token      kubernetes.io/service-account-token   3      114d
k8s-regcred                                         kubernetes.io/dockerconfigjson        1      110d
procurement-web-app-storage-secret                  Opaque                                1      106d
streamlit-auth-secrets                              Opaque                                1      23h
(base) QX12MD@MPCE-MBP-CL9QNQGH7G Desktop % kubectl apply -f sso-auth-secrets.yaml 
secret/procurement-web-app-storage-secret configured
(base) QX12MD@MPCE-MBP-CL9QNQGH7G Desktop % kubectl get secret procurement-web-app-storage-secret -n procurement-app
NAME                                 TYPE     DATA   AGE
procurement-web-app-storage-secret   Opaque   1      106d
(base) QX12MD@MPCE-MBP-CL9QNQGH7G Desktop % kubectl rollout restart deployment procurement-web-app -n procurement-app
deployment.apps/procurement-web-app restarted
(base) QX12MD@MPCE-MBP-CL9QNQGH7G Desktop % 