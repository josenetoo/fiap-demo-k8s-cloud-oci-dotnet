# 🎓 FIAP POS Tech - Deploy de Aplicação .NET no Kubernetes (Oracle OKE)

## 📚 DevOps e Arquitetura Cloud - Aula Prática

**Professor:** José Neto  
**Instituição:** FIAP - POS Tech  
**Curso:** DevOps e Arquitetura Cloud  

---

## 🎯 Objetivos da Aula

Ao final desta aula prática, você será capaz de:

- ✅ Criar e containerizar uma aplicação .NET 9
- ✅ Fazer push de imagens Docker para Oracle OCIR
- ✅ Provisionar um cluster Kubernetes na Oracle Cloud (OKE)
- ✅ Fazer deploy de aplicações no Kubernetes
- ✅ Configurar Traefik Ingress Controller
- ✅ Configurar Auto Scaling (HPA)

---

## 📋 Pré-requisitos

### ✅ Checklist

- [ ] Conta **Oracle Cloud** (Free Tier ou paga)
- [ ] **OCI CLI** instalado e configurado
- [ ] **kubectl** instalado
- [ ] **Docker** instalado e rodando
- [ ] **Helm** instalado
- [ ] **Auth Token** gerado no OCI

### 🔧 Instalação por Sistema Operacional

#### Linux (Ubuntu/Debian)

```bash
# Docker
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER

# kubectl
sudo snap install kubectl --classic

# OCI CLI
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"

# Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

#### macOS

```bash
# Docker Desktop - baixar de https://docker.com

# kubectl
brew install kubectl

# OCI CLI
brew install oci-cli

# Helm
brew install helm
```

#### Windows (PowerShell como Admin)

```powershell
# Docker Desktop - baixar de https://docker.com

# Chocolatey (se não tiver)
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# kubectl
choco install kubernetes-cli

# OCI CLI
choco install oci-cli

# Helm
choco install kubernetes-helm
```

### 🔧 Verificação

```bash
# Todos os sistemas
oci --version
kubectl version --client
docker --version
helm version
```

---

## 🚀 PARTE 1: Preparação do Ambiente Oracle Cloud

### 1.1 Configurar OCI CLI

```bash
oci setup config
# Siga as instruções interativas

# Testar
oci iam region list --output table
```

### 1.2 Gerar Auth Token

1. Console OCI > **Profile** > **User Settings**
2. **Auth Tokens** > **Generate Token**
3. **⚠️ COPIE O TOKEN IMEDIATAMENTE**

### 1.3 Definir Variáveis de Ambiente

#### Linux/macOS

```bash
export TENANCY_NAMESPACE=$(oci os ns get --query 'data' --raw-output)
export OCI_REGION=sa-saopaulo-1
export COMPARTMENT_ID=<SEU_COMPARTMENT_OCID>
export CLUSTER_NAME=fiap-oke-cluster
export OCIR_REPO_NAME=fiapstore-api
export OCIR_URI="${OCI_REGION}.ocir.io/${TENANCY_NAMESPACE}/${OCIR_REPO_NAME}"
export EMAIL=<SEU_EMAIL>
export AUTH_TOKEN=<SEU_AUTH_TOKEN>

echo "OCIR URI: $OCIR_URI"
```

#### Windows (PowerShell)

```powershell
$env:TENANCY_NAMESPACE = (oci os ns get --query 'data' --raw-output)
$env:OCI_REGION = "sa-saopaulo-1"
$env:COMPARTMENT_ID = "<SEU_COMPARTMENT_OCID>"
$env:CLUSTER_NAME = "fiap-oke-cluster"
$env:OCIR_REPO_NAME = "fiapstore-api"
$env:OCIR_URI = "$env:OCI_REGION.ocir.io/$env:TENANCY_NAMESPACE/$env:OCIR_REPO_NAME"
$env:EMAIL = "<SEU_EMAIL>"
$env:AUTH_TOKEN = "<SEU_AUTH_TOKEN>"

Write-Host "OCIR URI: $env:OCIR_URI"
```

---

## 🐳 PARTE 2: Build e Push da Imagem Docker

### 2.1 Clonar o Repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd demo-k8s-cloud-oci-net-fiap
```

### 2.2 Build Docker

#### Linux/macOS

```bash
# Build para AMD64 (compatível com OKE)
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load

# Testar localmente
docker run -d -p 8080:8080 --name fiapstore-test fiapstore-api:latest
sleep 5
curl http://localhost:8080/health
curl http://localhost:8080/api/produtos | jq

# Limpar
docker stop fiapstore-test && docker rm fiapstore-test
```

#### Windows (PowerShell)

```powershell
# Build para AMD64
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load

# Testar localmente
docker run -d -p 8080:8080 --name fiapstore-test fiapstore-api:latest
Start-Sleep -Seconds 5
Invoke-RestMethod -Uri http://localhost:8080/health
Invoke-RestMethod -Uri http://localhost:8080/api/produtos

# Limpar
docker stop fiapstore-test; docker rm fiapstore-test
```

### 2.3 Push para OCIR

#### Linux/macOS

```bash
# Login no OCIR
docker login ${OCI_REGION}.ocir.io \
    -u "${TENANCY_NAMESPACE}/oracleidentitycloudservice/${EMAIL}" \
    -p "${AUTH_TOKEN}"

# Tag e push
docker tag fiapstore-api:latest ${OCIR_URI}:latest
docker push ${OCIR_URI}:latest
```

#### Windows (PowerShell)

```powershell
# Login no OCIR
docker login "$env:OCI_REGION.ocir.io" `
    -u "$env:TENANCY_NAMESPACE/oracleidentitycloudservice/$env:EMAIL" `
    -p "$env:AUTH_TOKEN"

# Tag e push
docker tag fiapstore-api:latest "$env:OCIR_URI`:latest"
docker push "$env:OCIR_URI`:latest"
```

---

## ☸️ PARTE 3: Criação do Cluster OKE

### 3.1 Criar Cluster (Console OCI)

1. Menu **☰** > **Developer Services** > **Kubernetes Clusters (OKE)**
2. **Create Cluster** > **Quick Create**
3. Configure:
   - **Name**: `fiap-oke-cluster`
   - **Kubernetes version**: 1.28.x
   - **Shape**: VM.Standard.E4.Flex (2 OCPU, 16GB)
   - **Nodes**: 2
4. **Create Cluster**
5. **⏳ Aguarde ~15 minutos**

### 3.2 Configurar kubectl

#### Linux/macOS

```bash
# Obter OCID do cluster
export CLUSTER_OCID=$(oci ce cluster list \
    --compartment-id $COMPARTMENT_ID \
    --name $CLUSTER_NAME \
    --query "data[0].id" --raw-output)

# Criar kubeconfig
oci ce cluster create-kubeconfig \
    --cluster-id $CLUSTER_OCID \
    --file $HOME/.kube/config \
    --region $OCI_REGION \
    --token-version 2.0.0 \
    --kube-endpoint PUBLIC_ENDPOINT

# Verificar
kubectl get nodes
```

#### Windows (PowerShell)

```powershell
# Obter OCID do cluster
$env:CLUSTER_OCID = (oci ce cluster list `
    --compartment-id $env:COMPARTMENT_ID `
    --name $env:CLUSTER_NAME `
    --query "data[0].id" --raw-output)

# Criar kubeconfig
oci ce cluster create-kubeconfig `
    --cluster-id $env:CLUSTER_OCID `
    --file $HOME/.kube/config `
    --region $env:OCI_REGION `
    --token-version 2.0.0 `
    --kube-endpoint PUBLIC_ENDPOINT

# Verificar
kubectl get nodes
```

---

## 📦 PARTE 4: Deploy da Aplicação

### 4.1 Instalar Traefik Ingress Controller

```bash
# Adicionar repo Helm
helm repo add traefik https://traefik.github.io/charts
helm repo update

# Instalar Traefik
helm install traefik traefik/traefik \
    --namespace traefik \
    --create-namespace \
    --set service.type=LoadBalancer

# Aguardar IP (Ctrl+C quando aparecer o EXTERNAL-IP)
kubectl get svc -n traefik --watch
```

### 4.2 Criar Secret para OCIR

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

### 4.3 Atualizar e Aplicar Manifestos

#### Linux/macOS

```bash
# Atualizar deployment com URI do OCIR
sed -i.bak "s|<SEU_OCIR_URI>|$OCIR_URI|g" k8s/deployment.yaml

# Aplicar manifestos
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/ingress.yaml

# Verificar
kubectl get all -n fiap-store
```

#### Windows (PowerShell)

```powershell
# Atualizar deployment com URI do OCIR
(Get-Content k8s/deployment.yaml) -replace '<SEU_OCIR_URI>', $env:OCIR_URI | Set-Content k8s/deployment.yaml

# Aplicar manifestos
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/ingress.yaml

# Verificar
kubectl get all -n fiap-store
```

### 4.4 Testar a Aplicação

#### Linux/macOS

```bash
# Obter IP do Traefik
export TRAEFIK_IP=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "🌐 Aplicação disponível em: http://$TRAEFIK_IP"

# Testar endpoints
curl http://$TRAEFIK_IP/health
curl http://$TRAEFIK_IP/info | jq
curl http://$TRAEFIK_IP/api/produtos | jq

# Swagger
echo "📚 Swagger: http://$TRAEFIK_IP/swagger"
```

#### Windows (PowerShell)

```powershell
# Obter IP do Traefik
$TRAEFIK_IP = kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
Write-Host "Aplicação disponível em: http://$TRAEFIK_IP"

# Testar endpoints
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/health"
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/info"
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/api/produtos"

# Swagger
Write-Host "Swagger: http://$TRAEFIK_IP/swagger"
```

---

## 📊 PARTE 5: Monitoramento

### Comandos Úteis (Todos os SOs)

```bash
# Ver pods
kubectl get pods -n fiap-store

# Ver logs
kubectl logs -f -l app=fiapstore-api -n fiap-store

# Ver métricas
kubectl top pods -n fiap-store

# Ver HPA
kubectl get hpa -n fiap-store --watch

# Ver eventos
kubectl get events -n fiap-store --sort-by='.lastTimestamp'

# Logs do Traefik
kubectl logs -f -n traefik -l app.kubernetes.io/name=traefik
```

---

## 🧹 PARTE 6: Limpeza

### Linux/macOS

```bash
# Deletar recursos K8s
kubectl delete -f k8s/

# Deletar Traefik
helm uninstall traefik -n traefik
kubectl delete namespace traefik

# Deletar cluster (Console ou CLI)
oci ce cluster delete --cluster-id $CLUSTER_OCID --force
```

### Windows (PowerShell)

```powershell
# Deletar recursos K8s
kubectl delete -f k8s/

# Deletar Traefik
helm uninstall traefik -n traefik
kubectl delete namespace traefik

# Deletar cluster (Console ou CLI)
oci ce cluster delete --cluster-id $env:CLUSTER_OCID --force
```

---

## ❓ Troubleshooting

### ImagePullBackOff

```bash
kubectl describe pod -l app=fiapstore-api -n fiap-store
kubectl get secret ocir-secret -n fiap-store -o yaml
```

### Ingress não funciona

```bash
kubectl describe ingress fiapstore-ingress -n fiap-store
kubectl logs -n traefik -l app.kubernetes.io/name=traefik
```

### Pods não iniciam

```bash
kubectl logs -l app=fiapstore-api -n fiap-store
kubectl describe pod -l app=fiapstore-api -n fiap-store
```

---

## 🔗 Links Úteis

- [Oracle OKE](https://docs.oracle.com/en-us/iaas/Content/ContEng/home.htm)
- [Traefik Docs](https://doc.traefik.io/traefik/)
- [Kubernetes Docs](https://kubernetes.io/docs/)

---

**FIAP POS Tech - DevOps e Arquitetura Cloud**  
**Professor:** José Neto
