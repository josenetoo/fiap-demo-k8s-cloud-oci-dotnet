# ⚡ Comandos Rápidos - Oracle OKE + Traefik

> **Cheat sheet para Linux, macOS e Windows**

---

## 🔧 Setup Inicial

### Linux/macOS

```bash
export TENANCY_NAMESPACE=$(oci os ns get --query 'data' --raw-output)
export OCI_REGION=sa-saopaulo-1
export COMPARTMENT_ID=<SEU_COMPARTMENT_OCID>
export CLUSTER_NAME=fiap-oke-cluster
export OCIR_REPO_NAME=fiapstore-api
export OCIR_URI="${OCI_REGION}.ocir.io/${TENANCY_NAMESPACE}/${OCIR_REPO_NAME}"
export EMAIL=<SEU_EMAIL>
export AUTH_TOKEN=<SEU_AUTH_TOKEN>
```

### Windows (PowerShell)

```powershell
$env:TENANCY_NAMESPACE = (oci os ns get --query 'data' --raw-output)
$env:OCI_REGION = "sa-saopaulo-1"
$env:COMPARTMENT_ID = "<SEU_COMPARTMENT_OCID>"
$env:CLUSTER_NAME = "fiap-oke-cluster"
$env:OCIR_REPO_NAME = "fiapstore-api"
$env:OCIR_URI = "$env:OCI_REGION.ocir.io/$env:TENANCY_NAMESPACE/$env:OCIR_REPO_NAME"
$env:EMAIL = "<SEU_EMAIL>"
$env:AUTH_TOKEN = "<SEU_AUTH_TOKEN>"
```

---

## 🐳 Docker

### Build (Todos os SOs)

```bash
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load
```

### Testar Local

#### Linux/macOS

```bash
docker run -d -p 8080:8080 --name fiapstore-test fiapstore-api:latest
curl http://localhost:8080/health
docker stop fiapstore-test && docker rm fiapstore-test
```

#### Windows (PowerShell)

```powershell
docker run -d -p 8080:8080 --name fiapstore-test fiapstore-api:latest
Invoke-RestMethod -Uri http://localhost:8080/health
docker stop fiapstore-test; docker rm fiapstore-test
```

---

## 📦 OCIR - Push

### Linux/macOS

```bash
docker login ${OCI_REGION}.ocir.io \
    -u "${TENANCY_NAMESPACE}/oracleidentitycloudservice/${EMAIL}" \
    -p "${AUTH_TOKEN}"

docker tag fiapstore-api:latest ${OCIR_URI}:latest
docker push ${OCIR_URI}:latest
```

### Windows (PowerShell)

```powershell
docker login "$env:OCI_REGION.ocir.io" `
    -u "$env:TENANCY_NAMESPACE/oracleidentitycloudservice/$env:EMAIL" `
    -p "$env:AUTH_TOKEN"

docker tag fiapstore-api:latest "$env:OCIR_URI`:latest"
docker push "$env:OCIR_URI`:latest"
```

---

## ☸️ kubectl Config

### Linux/macOS

```bash
export CLUSTER_OCID=$(oci ce cluster list \
    --compartment-id $COMPARTMENT_ID \
    --name $CLUSTER_NAME \
    --query "data[0].id" --raw-output)

oci ce cluster create-kubeconfig \
    --cluster-id $CLUSTER_OCID \
    --file $HOME/.kube/config \
    --region $OCI_REGION \
    --token-version 2.0.0 \
    --kube-endpoint PUBLIC_ENDPOINT
```

### Windows (PowerShell)

```powershell
$env:CLUSTER_OCID = (oci ce cluster list `
    --compartment-id $env:COMPARTMENT_ID `
    --name $env:CLUSTER_NAME `
    --query "data[0].id" --raw-output)

oci ce cluster create-kubeconfig `
    --cluster-id $env:CLUSTER_OCID `
    --file $HOME/.kube/config `
    --region $env:OCI_REGION `
    --token-version 2.0.0 `
    --kube-endpoint PUBLIC_ENDPOINT
```

---

## 🌐 Traefik Ingress Controller

### Instalar (Todos os SOs)

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm install traefik traefik/traefik \
    --namespace traefik \
    --create-namespace \
    --set service.type=LoadBalancer
```

### Verificar

```bash
kubectl get pods -n traefik
kubectl get svc -n traefik
```

---

## 📦 Deploy Kubernetes

### Criar Secret OCIR

#### Linux/macOS

```bash
kubectl apply -f k8s/namespace.yaml

kubectl create secret docker-registry ocir-secret \
    --docker-server=${OCI_REGION}.ocir.io \
    --docker-username="${TENANCY_NAMESPACE}/oracleidentitycloudservice/${EMAIL}" \
    --docker-password="${AUTH_TOKEN}" \
    --docker-email="${EMAIL}" \
    -n fiap-store
```

#### Windows (PowerShell)

```powershell
kubectl apply -f k8s/namespace.yaml

kubectl create secret docker-registry ocir-secret `
    --docker-server="$env:OCI_REGION.ocir.io" `
    --docker-username="$env:TENANCY_NAMESPACE/oracleidentitycloudservice/$env:EMAIL" `
    --docker-password="$env:AUTH_TOKEN" `
    --docker-email="$env:EMAIL" `
    -n fiap-store
```

### Atualizar Deployment

#### Linux/macOS

```bash
sed -i.bak "s|<SEU_OCIR_URI>|$OCIR_URI|g" k8s/deployment.yaml
```

#### Windows (PowerShell)

```powershell
(Get-Content k8s/deployment.yaml) -replace '<SEU_OCIR_URI>', $env:OCIR_URI | Set-Content k8s/deployment.yaml
```

### Aplicar Manifestos (Todos os SOs)

```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/ingress.yaml
```

---

## 🧪 Testes

### Linux/macOS

```bash
# Obter IP
export TRAEFIK_IP=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# Testar
curl http://$TRAEFIK_IP/health
curl http://$TRAEFIK_IP/api/produtos | jq

# Criar produto
curl -X POST http://$TRAEFIK_IP/api/produtos \
    -H "Content-Type: application/json" \
    -d '{"nome":"Teste","descricao":"Desc","preco":99.90,"estoque":10}' | jq

echo "Swagger: http://$TRAEFIK_IP/swagger"
```

### Windows (PowerShell)

```powershell
# Obter IP
$TRAEFIK_IP = kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# Testar
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/health"
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/api/produtos"

# Criar produto
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/api/produtos" -Method Post `
    -ContentType "application/json" `
    -Body '{"nome":"Teste","descricao":"Desc","preco":99.90,"estoque":10}'

Write-Host "Swagger: http://$TRAEFIK_IP/swagger"
```

---

## 🔍 Monitoramento (Todos os SOs)

```bash
# Ver recursos
kubectl get all -n fiap-store

# Ver pods
kubectl get pods -n fiap-store

# Ver logs da aplicação
kubectl logs -f -l app=fiapstore-api -n fiap-store

# Ver logs do Traefik
kubectl logs -f -n traefik -l app.kubernetes.io/name=traefik

# Ver métricas
kubectl top pods -n fiap-store

# Ver HPA
kubectl get hpa -n fiap-store --watch

# Ver eventos
kubectl get events -n fiap-store --sort-by='.lastTimestamp'

# Ver Ingress
kubectl describe ingress fiapstore-ingress -n fiap-store
```

---

## 🔄 Operações (Todos os SOs)

```bash
# Escalar
kubectl scale deployment fiapstore-api --replicas=5 -n fiap-store

# Rollout status
kubectl rollout status deployment/fiapstore-api -n fiap-store

# Rollback
kubectl rollout undo deployment/fiapstore-api -n fiap-store

# Restart
kubectl rollout restart deployment/fiapstore-api -n fiap-store

# Port forward (debug)
kubectl port-forward svc/fiapstore-api-service 8080:80 -n fiap-store
```

---

## 🧹 Limpeza

### Linux/macOS

```bash
kubectl delete -f k8s/
helm uninstall traefik -n traefik
kubectl delete namespace traefik
oci ce cluster delete --cluster-id $CLUSTER_OCID --force
```

### Windows (PowerShell)

```powershell
kubectl delete -f k8s/
helm uninstall traefik -n traefik
kubectl delete namespace traefik
oci ce cluster delete --cluster-id $env:CLUSTER_OCID --force
```

---

## 🐛 Troubleshooting (Todos os SOs)

```bash
# Logs do pod
kubectl logs -l app=fiapstore-api -n fiap-store

# Logs do Traefik
kubectl logs -n traefik -l app.kubernetes.io/name=traefik

# Descrever pod com erro
kubectl describe pod -l app=fiapstore-api -n fiap-store

# Ver secret
kubectl get secret ocir-secret -n fiap-store -o yaml

# Testar service direto
kubectl port-forward svc/fiapstore-api-service 8080:80 -n fiap-store
```

---

**FIAP POS Tech - DevOps e Arquitetura Cloud**
