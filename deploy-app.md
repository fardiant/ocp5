# pull and push images
```
mkdir /root/.docker
cp /root/openshift_pull.json /root/.docker/config.json


podman pull registry.redhat.io/rhel10/postgresql-18
podman tag registry.redhat.io/rhel10/postgresql-18:latest  infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest
podman push infra.5g-deployment.lab:8443/rhel10/postgresql-18:latest --remove-signatures

podman pull docker.io/calvarado2004/exoplanets
podman tag docker.io/calvarado2004/exoplanets infra.5g-deployment.lab:8443/calvarado2004/exoplanets
podman push infra.5g-deployment.lab:8443/calvarado2004/exoplanets --remove-signatures
```

# modify pull-secret
```
oc get secret/pull-secret -n openshift-config --template='{{index .data ".dockerconfigjson" | base64decode}}' > /tmp/global-pull-secret.json
oc registry login --registry="infra.5g-deployment.lab:8443"  --auth-basic="xxx:xxxx"  --to=/tmp/global-pull-secret.json

oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=/tmp/global-pull-secret.jsonn
rm -f /tmp/global-pull-secret.json

```
