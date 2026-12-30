# pull from internet and push images to local repo
```
mkdir /root/.docker
cp /root/openshift_pull.json /root/.docker/config.json

podman pull registry.redhat.io/rhel10/postgresql-18
podman tag registry.redhat.io/rhel10/postgresql-18:latest  infra.5g-deployment.lab:9443/rhel10/postgresql-18:latest
podman push infra.5g-deployment.lab:9443/rhel10/postgresql-18:latest --remove-signatures

podman pull docker.io/calvarado2004/exoplanets
podman tag docker.io/calvarado2004/exoplanets infra.5g-deployment.lab:9443/calvarado2004/exoplanets
podman push infra.5g-deployment.lab:9443/calvarado2004/exoplanets --remove-signatures

podman pull registry.redhat.io/rhel10/postgresql-18
podman tag registry.redhat.io/rhel10/postgresql-18:latest  infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest
podman push infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest --remove-signatures

podman pull docker.io/calvarado2004/exoplanets
podman tag docker.io/calvarado2004/exoplanets infra.5g-deployment.lab:8443/calvarado2004/exoplanets
podman push infra.5g-deployment.lab:8443/calvarado2004/exoplanets --remove-signatures
```
# add tls infra.5g-deployment.lab..9443 to openshift
```
oc create configmap registry-cas -n openshift-config --from-file=infra.5g-deployment.lab..9443=/etc/pki/ca-trust/source/anchors/rootCA.pem
oc patch image.config.openshift.io/cluster --patch '{"spec":{"additionalTrustedCA":{"name":"registry-cas"}}}' --type=merge
```
# if app error because of TLS
```
oc set data configmap/registry-cas -n openshift-config  --from-file=infra.5g-deployment.lab..8443=/etc/pki/ca-trust/source/anchors/registry-cert.pem
```
# modify pull-secret
```
oc get secret/pull-secret -n openshift-config --template='{{index .data ".dockerconfigjson" | base64decode}}' > /tmp/global-pull-secret.json
oc registry login --registry="infra.5g-deployment.lab:8443"  --auth-basic="xxx:xxxx"  --to=/tmp/global-pull-secret.json

oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=/tmp/global-pull-secret.jsonn
rm -f /tmp/global-pull-secret.json

```

# create app
```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: exoplanet-local-cluster
  namespace: openshift-gitops
spec:
  destination:
    namespace: exoplanet
    server: https://cluster-proxy-addon-user.multicluster-engine.svc.cluster.local:9092/local-cluster
  project: default
  sources:
    - path: declarative-review/overlays/production
      repoURL: http://infra.5g-deployment.lab:3000/student/exoplanet.git
      targetRevision: main
  syncPolicy:
    automated:
      enabled: true
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - PruneLast=true
```

```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: openshift-gitops
spec:
  destination:
    namespace: test
    server: https://kubernetes.default.svc
  project: default
  source:
    path: declarative-review/overlays/production
    repoURL: http://infra.5g-deployment.lab:3000/student/exoplanet.git
    targetRevision: main
  syncPolicy:
    automated:
      enabled: true
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - PruneLast=true
```
