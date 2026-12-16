# Investigate any firing alerts or degraded cluster operators on the hub cluster by querying ClusterOperators, nodes, and firing alerts, then saves a root-cause report and proposed remediation plan(s) to an AnalysisResult custom resource.

<img width="1103" height="816" alt="image" src="https://github.com/user-attachments/assets/0222eeb9-b1df-4142-8e7f-8d8175b144aa" />

<img width="1427" height="523" alt="image" src="https://github.com/user-attachments/assets/9ddb6e06-b3d8-42bf-ab44-371fe1a3a8ab" />

# how mcpserver and skills they working together
```
apiVersion: agentic.openshift.io/v1alpha1
kind: AgenticRun
metadata:
  name: investigate-hub-cluster
  namespace: openshift-lightspeed
spec:
  request: "Investigate any firing alerts or degraded cluster operators on the hub cluster."
  analysis:
    agent: default
  execution:
    agent: default
  verification:
    agent: default
  tools:
    mcpServers:
      - name: kubernetes-mcp-server
        url: http://kubernetes-mcp-server.kubernetes-mcp-server.svc.cluster.local:8080/mcp
    skills:
      - image: quay.io/openshiftanalytics/agentic-skills:latest
        paths:
          - /skills/cluster-troubleshoot/investigate-alert

```

| Component | Role in the Sandbox | Analogy |
| :--- | :---: | ---: |
| skills (/skills/cluster-troubleshoot/investigate-alert) | Provides the Standard Operating Procedure (SOP) and pre-built diagnostic scripts | The runbook an SRE follows |
| mcpServers (kubernetes-mcp-server) | Provides structured read/write access to Kubernetes and OpenShift resources | The CLI / API client the SRE uses to inspect and fix the cluster |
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

oc patch agent default --type=merge -p '{"spec":{"maxTurns":25}}'

oc apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: lightspeed-agent-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-reader
subjects:
  - kind: ServiceAccount
    name: lightspeed-agent
    namespace: openshift-lightspeed
EOF

oc delete agenticrun investigate-hub-cluster -n openshift-lightspeed


podman run --rm --entrypoint="" quay.io/openshiftanalytics/agentic-skills:latest find / -maxdepth 3 -not -path "/proc/*" -not -path "/sys/*" -not -path "/usr/*" -not -path "/lib/*" -not -path "/var/*"
MNT=$(podman image mount quay.io/openshiftanalytics/agentic-skills:latest)
find "$MNT" -maxdepth 3
podman image unmount quay.io/openshiftanalytics/agentic-skills:latest

oc apply -f - <<'EOF'
apiVersion: agentic.openshift.io/v1alpha1
kind: AgenticRun
metadata:
  name: investigate-hub-cluster
  namespace: openshift-lightspeed
spec:
  request: "Investigate any firing alerts or degraded cluster operators on the hub cluster."
  analysis:
    agent: default
  execution:
    agent: default
  verification:
    agent: default
  tools:
    mcpServers:
      - name: kubernetes-mcp-server
        url: http://kubernetes-mcp-server.kubernetes-mcp-server.svc.cluster.local:8080/mcp
    skills:
      - image: quay.io/openshiftanalytics/agentic-skills:latest
        paths:
          - /skills/cluster-troubleshoot/investigate-alert
EOF


oc patch agent default --type=merge -p '{"spec":{"maxTurns":45}}'
oc delete agenticrun ota-5-0-0-to-5-0-1 ota-5-0-0-to-5-0-3 ota-5-0-0-to-5-0-4 -n openshift-lightspeed

oc rollout restart deployment/lightspeed-agentic-operator-controller-manager -n openshift-lightspeed
oc rollout restart deployment/cluster-version-operator -n openshift-cluster-version
oc get agenticrun,pods -n openshift-lightspeed -w
```
