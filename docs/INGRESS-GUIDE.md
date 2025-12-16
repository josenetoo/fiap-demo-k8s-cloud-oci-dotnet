# 🌐 Guia do Traefik Ingress Controller

> **Configuração de Traefik para roteamento de tráfego no Kubernetes**

---

## 📋 O que é Traefik?

O **Traefik** é um moderno reverse proxy e load balancer que facilita o deploy de microserviços. Ele é:

- **Cloud Native** - Projetado para Kubernetes
- **Automático** - Descobre serviços automaticamente
- **Dinâmico** - Configuração em tempo real sem restart
- **Observável** - Dashboard e métricas integradas

### Por que Traefik?

| Aspecto | Traefik | NGINX Ingress |
|---------|---------|---------------|
| Configuração | CRDs nativos | Annotations |
| Dashboard | Integrado | Separado |
| Let's Encrypt | Nativo | Cert-manager |
| Middlewares | CRDs flexíveis | Limitado |
| Hot Reload | Sim | Parcial |

---

## 🏗️ Arquitetura com Traefik

```
                    Internet
                        │
                        ▼
              ┌─────────────────┐
              │  Load Balancer  │
              │   (OCI/Cloud)   │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │     Traefik     │
              │   Ingress Ctrl  │
              │   + Dashboard   │
              └────────┬────────┘
                       │
         ┌─────────────┼─────────────┐
         │             │             │
         ▼             ▼             ▼
    ┌─────────┐  ┌─────────┐  ┌─────────┐
    │ Service │  │ Service │  │ Service │
    │   App1  │  │   App2  │  │   App3  │
    └─────────┘  └─────────┘  └─────────┘
```

---

## 🚀 Instalação do Traefik

### Via Helm (Recomendado)

```bash
# Adicionar repositório Helm
helm repo add traefik https://traefik.github.io/charts
helm repo update

# Instalar Traefik
helm install traefik traefik/traefik \
    --namespace traefik \
    --create-namespace \
    --set service.type=LoadBalancer

# Verificar instalação
kubectl get pods -n traefik
kubectl get svc -n traefik
```

### Opção 2: Manifesto YAML

```bash
# Aplicar CRDs e Traefik
kubectl apply -f https://raw.githubusercontent.com/traefik/traefik/v3.0/docs/content/reference/dynamic-configuration/kubernetes-crd-definition-v1.yml
kubectl apply -f https://raw.githubusercontent.com/traefik/traefik/v3.0/docs/content/reference/dynamic-configuration/kubernetes-crd-rbac.yml
```

### Verificar Instalação

```bash
# Ver pods do Traefik
kubectl get pods -n traefik

# Ver serviço (aguardar External IP)
kubectl get svc -n traefik

# Aguardar o LoadBalancer obter IP
kubectl get svc traefik -n traefik --watch
```

---

## 📦 Deploy da Aplicação com Traefik

### Passo 1: Aplicar Manifestos Base

#### Linux/macOS

```bash
# Criar namespace
kubectl apply -f k8s/namespace.yaml

# Criar secret OCIR
kubectl create secret docker-registry ocir-secret \
    --docker-server=${OCI_REGION}.ocir.io \
    --docker-username="${TENANCY_NAMESPACE}/oracleidentitycloudservice/${EMAIL}" \
    --docker-password="${AUTH_TOKEN}" \
    --docker-email="${EMAIL}" \
    -n fiap-store

# Aplicar manifestos
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
```

#### Windows (PowerShell)

```powershell
# Criar namespace
kubectl apply -f k8s/namespace.yaml

# Criar secret OCIR
kubectl create secret docker-registry ocir-secret `
    --docker-server="$env:OCI_REGION.ocir.io" `
    --docker-username="$env:TENANCY_NAMESPACE/oracleidentitycloudservice/$env:EMAIL" `
    --docker-password="$env:AUTH_TOKEN" `
    --docker-email="$env:EMAIL" `
    -n fiap-store

# Aplicar manifestos
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
```

### Passo 2: Aplicar Ingress

```bash
kubectl apply -f k8s/ingress.yaml
```

### Passo 3: Testar a Aplicação

#### Linux/macOS

```bash
# Obter IP do Traefik
export TRAEFIK_IP=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "Traefik IP: $TRAEFIK_IP"

# Testar endpoints
curl http://$TRAEFIK_IP/health
curl http://$TRAEFIK_IP/api/produtos | jq

# Swagger
echo "Swagger: http://$TRAEFIK_IP/swagger"
```

#### Windows (PowerShell)

```powershell
# Obter IP do Traefik
$TRAEFIK_IP = kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
Write-Host "Traefik IP: $TRAEFIK_IP"

# Testar endpoints
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/health"
Invoke-RestMethod -Uri "http://$TRAEFIK_IP/api/produtos"

# Swagger
Write-Host "Swagger: http://$TRAEFIK_IP/swagger"
```

---

## � Configura ções Avançadas

### IngressRoute (CRD Nativo do Traefik)

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: fiapstore-ingressroute
  namespace: fiap-store
spec:
  entryPoints:
    - web
  routes:
    - match: Host(`fiapstore.local`)
      kind: Rule
      services:
        - name: fiapstore-api-service
          port: 80
```

### Múltiplos Serviços (Path-based Routing)

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: multi-app-route
  namespace: fiap-store
spec:
  entryPoints:
    - web
  routes:
    - match: Host(`apps.fiap.local`) && PathPrefix(`/api`)
      kind: Rule
      services:
        - name: fiapstore-api-service
          port: 80
    - match: Host(`apps.fiap.local`) && PathPrefix(`/admin`)
      kind: Rule
      services:
        - name: admin-service
          port: 80
```

### Rate Limiting com Middleware

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: ratelimit
  namespace: fiap-store
spec:
  rateLimit:
    average: 100
    burst: 50
---
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: fiapstore-ingressroute
  namespace: fiap-store
spec:
  entryPoints:
    - web
  routes:
    - match: Host(`fiapstore.local`)
      kind: Rule
      middlewares:
        - name: ratelimit
      services:
        - name: fiapstore-api-service
          port: 80
```

### CORS Middleware

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: cors
  namespace: fiap-store
spec:
  headers:
    accessControlAllowMethods:
      - "GET"
      - "POST"
      - "PUT"
      - "DELETE"
      - "OPTIONS"
    accessControlAllowOriginList:
      - "*"
    accessControlMaxAge: 100
    addVaryHeader: true
```

### SSL/TLS com Let's Encrypt

```yaml
# values.yaml para Helm
additionalArguments:
  - "--certificatesresolvers.letsencrypt.acme.email=seu@email.com"
  - "--certificatesresolvers.letsencrypt.acme.storage=/data/acme.json"
  - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
```

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: fiapstore-secure
  namespace: fiap-store
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`fiapstore.example.com`)
      kind: Rule
      services:
        - name: fiapstore-api-service
          port: 80
  tls:
    certResolver: letsencrypt
```

---

## � Monuitoramento

### Ver Logs do Traefik

#### Linux/macOS

```bash
# Logs do Traefik
kubectl logs -f -n traefik -l app.kubernetes.io/name=traefik

# Logs com filtro
kubectl logs -f -n traefik -l app.kubernetes.io/name=traefik | grep fiapstore
```

#### Windows (PowerShell)

```powershell
# Logs do Traefik
kubectl logs -f -n traefik -l app.kubernetes.io/name=traefik

# Logs com filtro
kubectl logs -n traefik -l app.kubernetes.io/name=traefik | Select-String "fiapstore"
```

### Verificar Configuração

```bash
# Ver IngressRoutes
kubectl get ingressroute -n fiap-store

# Ver Middlewares
kubectl get middleware -n fiap-store

# Descrever Ingress
kubectl describe ingress fiapstore-ingress -n fiap-store
```

---

## 🐛 Troubleshooting

### Ingress não funciona

```bash
# Verificar se o Traefik está rodando
kubectl get pods -n traefik

# Verificar eventos do Ingress
kubectl describe ingress fiapstore-ingress -n fiap-store

# Verificar se o Service está acessível
kubectl get endpoints fiapstore-api-service -n fiap-store
```

### 404 Not Found

```bash
# Verificar se o path está correto
kubectl describe ingress fiapstore-ingress -n fiap-store

# Verificar logs do Traefik
kubectl logs -n traefik -l app.kubernetes.io/name=traefik

# Testar Service diretamente
kubectl port-forward svc/fiapstore-api-service 8080:80 -n fiap-store
curl http://localhost:8080/health
```

### 502 Bad Gateway

```bash
# Verificar se os pods estão rodando
kubectl get pods -n fiap-store

# Verificar logs dos pods
kubectl logs -l app=fiapstore-api -n fiap-store

# Verificar health check
kubectl describe pod -l app=fiapstore-api -n fiap-store
```

---

## 🧹 Limpeza

```bash
# Remover Ingress
kubectl delete -f k8s/ingress.yaml

# Remover Traefik (Helm)
helm uninstall traefik -n traefik
kubectl delete namespace traefik
```

---

## 📚 Recursos Adicionais

- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Traefik Kubernetes CRDs](https://doc.traefik.io/traefik/routing/providers/kubernetes-crd/)
- [Traefik Helm Chart](https://github.com/traefik/traefik-helm-chart)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

---

**FIAP POS Tech - DevOps e Arquitetura Cloud**
