# doc
```
https://docs.google.com/document/d/1JEH4WHQwmLxtmt0TSo1w82SiBqKmRamRx1f6nHui24M/edit?tab=t.5a138yhxuqcy
https://docs.google.com/document/d/1LoW-jRjN69Ypj_55QYKY1sfiQOP9DmszKgrXYsXr4E8/edit?tab=t.0#heading=h.32uxpyazbo5c
https://github.com/containers/kubernetes-mcp-server
```

# MCP deployment
```
export KUBECONFIG=~/.kcli/clusters/hub/auth/kubeconfig

curl -fsSL https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz -o /tmp/helm.tar.gz && tar -xzf /tmp/helm.tar.gz -C /tmp && mv /tmp/linux-amd64/helm /usr/local/bin/helm && rm -rf /tmp/helm.tar.gz /tmp/linux-amd64

helm upgrade -i -n kubernetes-mcp-server --create-namespace kubernetes-mcp-server \
  oci://ghcr.io/containers/charts/kubernetes-mcp-server \
  --set openshift=true \
  --set ingress.host=kubernetes-mcp-server.apps.hub.5g-deployment.lab \
  --set 'config.toolsets={core,config,helm,kubevirt}'

helm list -A
```

# add policy
```
oc adm policy add-cluster-role-to-user admin  system:serviceaccount:openshift-lightspeed:lightspeed-service-api
oc adm policy add-cluster-role-to-user cluster-admin -z kubernetes-mcp-server -n kubernetes-mcp-server
oc auth can-i create namespaces --as=system:serviceaccount:kubernetes-mcp-server:kubernetes-mcp-server
`````````


# create cm for cert
```
# 1st cert
openssl s_client -showcerts -servername models.corp.redhat.com -connect models.corp.redhat.com:443 </dev/null 2>/dev/null   | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' > /tmp/full.crt

# 2nd cert
python3 - <<'EOF'
import subprocess, glob, re

files = glob.glob("/etc/pki/ca-trust/source/anchors/*") + ["/etc/pki/tls/certs/ca-bundle.crt"]
found = []
for f in files:
    try:
        text = open(f).read()
    except Exception:
        continue
    for pem in re.findall(r"-----BEGIN CERTIFICATE-----.*?-----END CERTIFICATE-----", text, re.S):
        out = subprocess.check_output(["openssl", "x509", "-noout", "-subject", "-issuer"], input=pem.encode()).decode()
        if "2023 Certificate Authority RHCSv2" in out or "Red Hat" in out:
            print("Found in", f, ":\n", out.strip())
            found.append(pem)

open("/tmp/rh-root.pem", "w").write("\n".join(dict.fromkeys(found)) + "\n")
EOF

# join cert
cat full.crt > join.pem
cat rh-root.pem >> join.pem


# test the cert
openssl crl2pkcs7 -nocrl -certfile join.pem | openssl pkcs7 -print_certs -text -noout | grep -E 'Subject:|Issuer:'|sort|uniq
        Issuer: CN=Internal Root CA/emailAddress=xxxxxxxc@xxxxxxxx
        Issuer:  Certificate Authority 
        Subject: Internal Root CA/emailAddress=xxxxxxxxx@xxxxxxx
        Subject: 
        Subject: 3 Certificate Authority 


# create cm with cert
oc create configmap redhat-it-ca   --from-file=ca-bundle.crt=/tmp/join.pem   -n openshift-lightspeed
```

# create secret with apitoken
```
oc create secret generic credentials  --from-literal=apitoken="xxxxxxxxxx"  -n openshift-lightspeed
```

# OLSconfig
```
cat << EOF > olsconfig.yaml
apiVersion: ols.openshift.io/v1alpha1
kind: OLSConfig
metadata:
  name: cluster
spec:
  # 1. Enable MCP Server Integration Feature Gate
  featureGates:
    - MCPServer

  # 2. Custom MCP Server Definition
  mcpServers:
    - name: kubernetes-mcp-server
      url: http://kubernetes-mcp-server.kubernetes-mcp-server.svc.cluster.local:8080/mcp
      timeout: 30

  # 3. LLM Provider (Qwen3.8-27B-FP8)
  llm:
    providers:
      - name: corp-vllm
        type: rhoai_vllm
        url: https://models.corp.redhat.com/oai/v1
        credentialsSecretRef:
          name: credentials
        models:
          - name: Qwen3.8-27B-FP8
            contextWindowSize: 262144

  # 4. Core Platform & Tool Approvals
  ols:
    defaultProvider: corp-vllm
    defaultModel: Qwen3.8-27B-FP8
    logLevel: INFO
    conversationCache:
      type: postgres
      postgres:
        maxConnections: 2000
        sharedBuffers: 256MB
    additionalCAConfigMapRef:
      name: redhat-it-ca
    toolsApprovalConfig:
      approvalType: tool_annotations
      approvalTimeout: 600
    maxIterations: 5
    mcpKubeServerConfig:
      timeout: 60
    guardrails:
      toolResultInspection:
        enabled: false
EOF
````

# Agentic run
https://docs.google.com/document/d/1MttXJTVXW3i1669huXz85oP3fwVZqHoTiKDh26Oxnww/edit?tab=t.4ynd6ezafmkh#heading=h.pmggbipqoft5


# working

```
API_TOKEN=$(oc get secret credentials -n openshift-lightspeed -o jsonpath='{.data.apitoken}' | base64 -d)

oc create secret generic agentic-llm-secret   --from-literal=OPENAI_API_KEY="$API_TOKEN"   -n openshift-lightspeed

oc apply -f - <<'EOF'
apiVersion: agentic.openshift.io/v1alpha1
kind: LLMProvider
metadata:
  name: corp-vllm
spec:
  openAI:
    credentialsSecret:
      name: agentic-llm-secret
    url: https://models.corp.redhat.com/oai/v1
  type: OpenAI
EOF

oc apply -f - <<'EOF'
apiVersion: agentic.openshift.io/v1alpha1
kind: Agent
metadata:
  name: default
spec:
  llmProvider:
    name: corp-vllm
  maxTurns: 200
  model: Qwen3.8-27B-FP8
EOF

oc apply -f - <<'EOF'
apiVersion: agentic.openshift.io/v1alpha1
kind: ApprovalPolicy
metadata:
  name: cluster
spec:
  stages:
    - name: Analysis
      approval: Automatic
    - name: Execution
      approval: Manual
    - name: Verification
      approval: Automatic
EOF
```



# not used
```
TOKEN=$(oc get secret credentials -n openshift-lightspeed -o jsonpath='{.data.apitoken}' | base64 -d)
oc patch secret credentials -n openshift-lightspeed --type=merge -p "{\"stringData\":{\"OPENAI_API_KEY\":\"${TOKEN}\"}}"
```

```
oc apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: lightspeed-agent-cluster-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-reader
subjects:
- kind: ServiceAccount
  name: lightspeed-agent
  namespace: openshift-lightspeed
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: lightspeed-agent-monitoring-view
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-monitoring-view
subjects:
- kind: ServiceAccount
  name: lightspeed-agent
  namespace: openshift-lightspeed
EOF

```

```
oc apply -f - <<'EOF'
apiVersion: agentic.openshift.io/v1alpha1
kind: LLMProvider
metadata:
  name: corp-vllm
spec:
  type: OpenAI
  openAI:
    credentialsSecret:
      name: credentials
    url: https://models.corp.redhat.com/oai/v1
---
apiVersion: agentic.openshift.io/v1alpha1
kind: Agent
metadata:
  name: default
spec:
  llmProvider:
    name: corp-vllm
  model: Qwen3.8-27B-FP8
  maxTurns: 200
EOF
```
 # from the internet
```
kind: Agent
metadata:
  name: default
spec:
  llmProvider:
    name: openai
  model: gpt-5.6-sol

kind: ApprovalPolicy
spec:
  stages:
    - name: Analysis
      approval: Automatic
    - name: Execution
      approval: Manual
    - name: Verification
      approval: Automatic

kind: AgenticRun
spec:
  tools:
    skills:
      - image: .../agentic-skills
        paths:
          - .../investigate-alert
```
