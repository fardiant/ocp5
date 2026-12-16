# modify secret

# pull and push images
```

```

# modify pull-secret
```
oc get secret/pull-secret -n openshift-config --template='{{index .data ".dockerconfigjson" | base64decode}}' > /tmp/global-pull-secret.json
oc registry login --registry="infra.5g-deployment.lab:8443"  --auth-basic="xxx:xxxx"  --to=/tmp/global-pull-secret.json

oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=/tmp/global-pull-secret.jsonn
rm -f /tmp/global-pull-secret.json

```
