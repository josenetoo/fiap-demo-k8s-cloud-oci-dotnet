# 🌐 Guia Completo - Console Oracle Cloud

> **Instruções detalhadas para executar todos os passos via Console OCI**

---

## 📋 Índice

1. [Configuração Inicial](#1-configuração-inicial)
2. [Criar Repositório OCIR](#2-criar-repositório-ocir)
3. [Criar Cluster OKE](#3-criar-cluster-oke)
4. [Verificar Recursos](#4-verificar-recursos)
5. [Deletar Recursos](#5-deletar-recursos)

---

## 1. Configuração Inicial

### 1.1 Acessar o Console OCI

1. Acesse: https://cloud.oracle.com
2. Insira seu **Cloud Account Name** (tenancy)
3. Clique em **"Next"**
4. Faça login com suas credenciais

### 1.2 Verificar Região

1. No canto superior direito, verifique a **região** selecionada
2. Para este lab, recomendamos: **Brazil East (São Paulo)** - `sa-saopaulo-1`
3. Clique na região para alterar se necessário

### 1.3 Criar Compartment (se necessário)

1. Menu **☰** > **Identity & Security** > **Compartments**
2. Clique em **"Create Compartment"**
3. Configure:
   - **Name**: `fiap-compartment`
   - **Description**: `Compartment para projetos FIAP`
   - **Parent Compartment**: root (ou outro de sua escolha)
4. Clique em **"Create Compartment"**

### 1.4 Gerar Auth Token

1. Clique no **ícone do perfil** (canto superior direito)
2. Clique em **"User Settings"**
3. No menu lateral esquerdo, clique em **"Auth Tokens"**
4. Clique em **"Generate Token"**
5. Configure:
   - **Description**: `ocir-token`
6. Clique em **"Generate Token"**
7. **⚠️ IMPORTANTE:** Copie o token imediatamente!
8. Salve em local seguro (não será mostrado novamente)

### 1.5 Obter Informações Importantes

Anote as seguintes informações (você precisará delas):

| Informação | Onde encontrar | Exemplo |
|------------|----------------|---------|
| **Tenancy OCID** | Profile > Tenancy | `ocid1.tenancy.oc1..aaa...` |
| **User OCID** | Profile > User Settings | `ocid1.user.oc1..aaa...` |
| **Compartment OCID** | Identity > Compartments | `ocid1.compartment.oc1..aaa...` |
| **Tenancy Namespace** | Profile > Tenancy > Object Storage Settings | `grxxxxxxxxxx` |
| **Region** | Canto superior direito | `sa-saopaulo-1` |
| **Auth Token** | User Settings > Auth Tokens | (gerado acima) |

---

## 2. Criar Repositório OCIR

### Passo a Passo

1. **Navegar para Container Registry**
   - Menu **☰** > **Developer Services** > **Container Registry**

2. **Criar Repositório**
   - Clique em **"Create Repository"**

3. **Configurar Repositório**
   
   **Repository configuration:**
   - **Compartment**: Selecione seu compartment (ex: `fiap-compartment`)
   - **Repository name**: `fiapstore-api`
   
   **Access:**
   - Selecione: **Private**
   
   **Immutable tags:**
   - Deixe **desmarcado**

4. **Criar**
   - Clique em **"Create"**
   - Aguarde a confirmação

5. **Anotar Informações**
   - Na lista de repositórios, clique em **fiapstore-api**
   - Anote o **Full path** (formato: `<region>.ocir.io/<namespace>/fiapstore-api`)

### Push da Imagem (Terminal)

Mesmo usando o Console, você precisará do terminal para fazer push:

```bash
# Definir variáveis
export OCI_REGION=sa-saopaulo-1
export TENANCY_NAMESPACE=<SEU_NAMESPACE>
export OCIR_URI="${OCI_REGION}.ocir.io/${TENANCY_NAMESPACE}/fiapstore-api"

# Login no OCIR
# Username: <namespace>/oracleidentitycloudservice/<seu-email>
# Password: <auth-token>
docker login ${OCI_REGION}.ocir.io

# Build (se ainda não fez)
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load

# Tag e push
docker tag fiapstore-api:latest ${OCIR_URI}:latest
docker push ${OCIR_URI}:latest
```

### Verificar Imagem no Console

1. Menu **☰** > **Developer Services** > **Container Registry**
2. Clique no repositório **fiapstore-api**
3. Você verá a imagem com tag **latest**
4. Verifique:
   - ✅ Image digest
   - ✅ Size
   - ✅ Pushed at (data/hora)

---

## 3. Criar Cluster OKE

### 3.1 Iniciar Criação do Cluster

1. **Navegar para OKE**
   - Menu **☰** > **Developer Services** > **Kubernetes Clusters (OKE)**

2. **Criar Cluster**
   - Clique em **"Create Cluster"**

3. **Selecionar Tipo de Criação**
   - Selecione: **Quick Create** (recomendado)
   - Clique em **"Submit"**

### 3.2 Configurar Cluster (Quick Create)

**Cluster configuration:**

| Campo | Valor |
|-------|-------|
| **Name** | `fiap-oke-cluster` |
| **Compartment** | Selecione seu compartment |
| **Kubernetes version** | 1.28.x (ou mais recente) |

**Network configuration:**

| Campo | Valor |
|-------|-------|
| **Network type** | VCN-native pod networking |
| **VCN** | Create new VCN |
| **Kubernetes API endpoint** | Public endpoint |
| **Kubernetes worker nodes** | Private workers |

**Node pool configuration:**

| Campo | Valor |
|-------|-------|
| **Shape** | VM.Standard.E4.Flex |
| **OCPUs** | 2 |
| **Memory (GB)** | 16 |
| **Image** | Oracle Linux 8 |
| **Number of nodes** | 2 |

**Advanced options (opcional):**
- Deixe os valores padrão

### 3.3 Revisar e Criar

1. Clique em **"Next"**
2. Revise todas as configurações
3. Clique em **"Create Cluster"**
4. **⏳ Aguarde ~15-20 minutos**
5. O status mudará de "Creating" para **"Active"**

### 3.4 Configurar kubectl

Após o cluster estar **Active**:

1. Na página do cluster, clique em **"Access Cluster"**
2. Selecione **"Local Access"**
3. Copie o comando exibido e execute no terminal:

```bash
# Exemplo do comando (será diferente para você)
oci ce cluster create-kubeconfig \
    --cluster-id ocid1.cluster.oc1.sa-saopaulo-1.xxx \
    --file $HOME/.kube/config \
    --region sa-saopaulo-1 \
    --token-version 2.0.0 \
    --kube-endpoint PUBLIC_ENDPOINT

# Verificar conexão
kubectl get nodes
```

---

## 4. Verificar Recursos

### 4.1 Verificar Cluster OKE

1. Menu **☰** > **Developer Services** > **Kubernetes Clusters**
2. Clique no cluster **fiap-oke-cluster**

**Informações disponíveis:**

| Aba | O que verificar |
|-----|-----------------|
| **Cluster Details** | Status, versão K8s, endpoints |
| **Node Pools** | Status dos node pools, número de nodes |
| **Quick Start** | Comandos para configurar kubectl |
| **Metrics** | Uso de CPU, memória, rede |
| **Work Requests** | Histórico de operações |

### 4.2 Verificar Node Pool

1. Na página do cluster, clique na aba **"Node Pools"**
2. Clique no node pool **pool1**

**Verificar:**
- ✅ Status: **Active**
- ✅ Nodes: 2/2 Ready
- ✅ Shape: VM.Standard.E4.Flex

### 4.3 Verificar Nodes (Compute Instances)

1. Menu **☰** > **Compute** > **Instances**
2. Filtre pelo compartment do cluster
3. Você verá 2 instâncias com nomes como `oke-cxxx-nxxx`

**Verificar:**
- ✅ State: **Running**
- ✅ Shape: VM.Standard.E4.Flex

### 4.4 Verificar VCN

1. Menu **☰** > **Networking** > **Virtual Cloud Networks**
2. Clique na VCN criada pelo Quick Create (nome similar ao cluster)

**Verificar:**
- ✅ Subnets criadas (pública e privada)
- ✅ Route Tables configuradas
- ✅ Security Lists configuradas
- ✅ Internet Gateway (para subnet pública)
- ✅ NAT Gateway (para subnet privada)

### 4.5 Verificar Load Balancer

Após criar o Service do tipo LoadBalancer:

1. Menu **☰** > **Networking** > **Load Balancers**
2. Você verá um LB criado automaticamente pelo Kubernetes

**Verificar:**
- ✅ State: **Active**
- ✅ Public IP Address (use para acessar a aplicação)
- ✅ Backend Sets configurados
- ✅ Listeners na porta 80

### 4.6 Verificar OCIR

1. Menu **☰** > **Developer Services** > **Container Registry**
2. Clique no repositório **fiapstore-api**

**Verificar:**
- ✅ Imagem com tag **latest**
- ✅ Tamanho da imagem
- ✅ Data do push

---

## 5. Deletar Recursos

### ⚠️ IMPORTANTE: Execute na ordem correta!

### 5.1 Deletar Recursos Kubernetes (Terminal)

```bash
# Deletar todos os recursos do namespace
kubectl delete namespace fiap-store

# Ou deletar individualmente
kubectl delete -f k8s/hpa.yaml
kubectl delete -f k8s/service.yaml
kubectl delete -f k8s/deployment.yaml
kubectl delete -f k8s/configmap.yaml
kubectl delete secret ocir-secret -n fiap-store
kubectl delete -f k8s/namespace.yaml
```

### 5.2 Deletar Load Balancer (se necessário)

O Load Balancer é deletado automaticamente quando o Service é removido. Mas se persistir:

1. Menu **☰** > **Networking** > **Load Balancers**
2. Selecione o Load Balancer
3. Clique em **"Terminate"**
4. Confirme a exclusão

### 5.3 Deletar Cluster OKE

1. Menu **☰** > **Developer Services** > **Kubernetes Clusters**
2. Clique no cluster **fiap-oke-cluster**
3. Clique em **"Delete Cluster"**
4. Configure:
   - ✅ **Delete associated resources** (VCN, subnets, etc.)
5. Digite o nome do cluster para confirmar
6. Clique em **"Delete"**
7. **⏳ Aguarde ~10-15 minutos**

### 5.4 Deletar Imagens OCIR

1. Menu **☰** > **Developer Services** > **Container Registry**
2. Clique no repositório **fiapstore-api**
3. Selecione todas as imagens
4. Clique em **"Delete"**
5. Confirme a exclusão

### 5.5 Deletar Repositório OCIR

1. Menu **☰** > **Developer Services** > **Container Registry**
2. Selecione o repositório **fiapstore-api**
3. Clique em **"Delete"**
4. Confirme a exclusão

### 5.6 Verificar VCN (se não deletada automaticamente)

1. Menu **☰** > **Networking** > **Virtual Cloud Networks**
2. Se a VCN do cluster ainda existir:
   - Clique na VCN
   - Delete todos os recursos internos primeiro (subnets, gateways, etc.)
   - Depois delete a VCN

### 5.7 Verificar Compute Instances

1. Menu **☰** > **Compute** > **Instances**
2. Verifique se as instâncias do node pool foram terminadas
3. Se ainda existirem, aguarde ou termine manualmente

### Verificação Final

Verifique se todos os recursos foram deletados:

| Serviço | O que verificar |
|---------|-----------------|
| **OKE** | Nenhum cluster listado |
| **OCIR** | Nenhum repositório listado |
| **Compute** | Nenhuma instância do cluster |
| **Networking** | VCN deletada |
| **Load Balancers** | Nenhum LB do cluster |

**✅ Tudo limpo!** Seus créditos estão preservados.

---

## 💡 Dicas Importantes

### Durante a Criação

1. **Paciência**: Criação de cluster leva tempo (~15-20 min)
2. **Região**: Use a região mais próxima (sa-saopaulo-1 para Brasil)
3. **Compartment**: Organize recursos em compartments
4. **Quick Create**: Use para simplificar a criação
5. **Acompanhe**: Monitore o status no Console

### Durante o Uso

1. **Monitore custos**: Use Cost Analysis no Console
2. **Verifique recursos**: Periodicamente no Console
3. **Logs**: Use OCI Logging para troubleshooting
4. **Métricas**: Acompanhe no Console ou via kubectl

### Durante a Exclusão

1. **Ordem correta**: K8s resources → Cluster → OCIR
2. **Aguarde**: Cada passo leva alguns minutos
3. **Verifique**: Confirme que tudo foi deletado
4. **Load Balancers**: Podem ficar órfãos, delete manualmente

---

## 🆘 Troubleshooting

### Cluster não cria

**Possíveis causas:**
- Limite de recursos atingido
- Permissões insuficientes
- Região sem capacidade

**Soluções:**
- Verifique limites em **Governance** > **Limits**
- Verifique policies do compartment
- Tente outra região

### Nodes não ficam Ready

**Possíveis causas:**
- Problema de rede
- Imagem não disponível
- Recursos insuficientes

**Soluções:**
- Verifique VCN e subnets
- Verifique Security Lists
- Verifique logs dos nodes

### kubectl não conecta

**Possíveis causas:**
- kubeconfig incorreto
- Endpoint não acessível
- Token expirado

**Soluções:**
- Recrie o kubeconfig
- Verifique se o endpoint é público
- Verifique firewall local

### ImagePullBackOff

**Possíveis causas:**
- Secret incorreto
- Imagem não existe
- Permissões OCIR

**Soluções:**
- Verifique o secret `ocir-secret`
- Verifique se a imagem existe no OCIR
- Verifique username/password do OCIR

---

## 📚 Recursos Adicionais

### Documentação Oracle

- [OKE Documentation](https://docs.oracle.com/en-us/iaas/Content/ContEng/home.htm)
- [OCIR Documentation](https://docs.oracle.com/en-us/iaas/Content/Registry/home.htm)
- [OCI Console Guide](https://docs.oracle.com/en-us/iaas/Content/GSG/Concepts/console.htm)

### Tutoriais

- [OKE Quick Start](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcreatingclusterusingoke_topic-Using_the_Console_to_create_a_Quick_Cluster_with_Default_Settings.htm)
- [Push Images to OCIR](https://docs.oracle.com/en-us/iaas/Content/Registry/Tasks/registrypushingimagesusingthedockercli.htm)

---

**💡 Lembre-se:** O Console é ótimo para aprender e visualizar, mas CLI é melhor para automação!

---

**FIAP POS Tech - DevOps e Arquitetura Cloud**
