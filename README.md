# 🎓 Demo Kubernetes na Oracle Cloud - FIAP POS Tech

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28-326CE5?logo=kubernetes)](https://kubernetes.io/)
[![Oracle Cloud](https://img.shields.io/badge/Oracle-OKE-F80000?logo=oracle)](https://www.oracle.com/cloud/compute/container-engine-kubernetes/)
[![Docker](https://img.shields.io/badge/Docker-24.0-2496ED?logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Projeto educacional para demonstração de deploy de aplicações .NET no Kubernetes (Oracle OKE)**  
> Desenvolvido para o curso de **DevOps e Arquitetura Cloud** da **FIAP POS Tech**

---

## 📋 Sobre o Projeto

Este repositório contém uma aplicação .NET 9 (API REST) completa, pronta para ser deployada no Kubernetes usando Oracle Container Engine for Kubernetes (OKE). O projeto foi desenvolvido especificamente para aulas hands-on, com foco em ensinar conceitos de containerização, orquestração e cloud computing.

### 🎯 Objetivos Educacionais

- Demonstrar containerização de aplicações .NET
- Ensinar conceitos de Kubernetes na prática
- Mostrar integração com serviços Oracle Cloud (OKE, OCIR)
- Apresentar boas práticas de deploy e operação
- Introduzir conceitos de auto scaling e monitoramento
- Configurar Ingress Controller (NGINX) para roteamento

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Oracle Cloud Infrastructure                          │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                     Oracle Kubernetes Engine (OKE)                    │  │
│  │  ┌─────────────────────────────────────────────────────────────────┐  │  │
│  │  │                    Namespace: fiap-store                        │  │  │
│  │  │                                                                 │  │  │
│  │  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │  │  │
│  │  │   │   Pod 1     │    │   Pod 2     │    │   Pod 3     │        │  │  │
│  │  │   │ fiapstore   │    │ fiapstore   │    │ fiapstore   │        │  │  │
│  │  │   │   :8080     │    │   :8080     │    │   :8080     │        │  │  │
│  │  │   └──────┬──────┘    └──────┬──────┘    └──────┬──────┘        │  │  │
│  │  │          │                  │                  │               │  │  │
│  │  │          └──────────────────┼──────────────────┘               │  │  │
│  │  │                             │                                  │  │  │
│  │  │                    ┌────────┴────────┐                         │  │  │
│  │  │                    │    Service      │                         │  │  │
│  │  │                    │   ClusterIP     │                         │  │  │
│  │  │                    │     :80         │                         │  │  │
│  │  │                    └────────┬────────┘                         │  │  │
│  │  │                             │                                  │  │  │
│  │  │                    ┌────────┴────────┐                         │  │  │
│  │  │                    │    Traefik      │                         │  │  │
│  │  │                    │ Ingress Ctrl    │                         │  │  │
│  │  │                    └────────┬────────┘                         │  │  │
│  │  └─────────────────────────────┼───────────────────────────────────┘  │  │
│  │                                │                                      │  │
│  │                       ┌────────┴────────┐                             │  │
│  │                       │  Load Balancer  │                             │  │
│  │                       │   Public IP     │                             │  │
│  │                       └────────┬────────┘                             │  │
│  └────────────────────────────────┼──────────────────────────────────────┘  │
└───────────────────────────────────┼─────────────────────────────────────────┘
                                    │
                           ┌────────┴────────┐
                           │    Usuários     │
                           │   Internet      │
                           └─────────────────┘
```

### 📋 Componentes da Arquitetura

#### Oracle Cloud Services
- **Oracle OKE**: Kubernetes gerenciado
- **Oracle OCIR**: Registry privado de containers
- **OCI Load Balancer**: Balanceamento de carga externo
- **VCN**: Virtual Cloud Network (rede isolada)

#### Kubernetes Resources
- **Namespace**: `fiap-store` (isolamento lógico)
- **Deployment**: 3 réplicas da aplicação
- **Service**: ClusterIP (interno) ou LoadBalancer (externo)
- **Ingress**: Traefik Ingress Controller para roteamento
- **ConfigMap**: Variáveis de ambiente
- **Secret**: Credenciais do OCIR
- **HPA**: Auto scaling (2-10 pods)

---

## 🚀 Tecnologias Utilizadas

### Backend
- **.NET 9** - Framework principal
- **ASP.NET Core** - Web API
- **Minimal APIs** - Endpoints modernos
- **Swagger/OpenAPI** - Documentação da API

### Containerização & Orquestração
- **Docker** - Containerização
- **Kubernetes** - Orquestração
- **Oracle OKE** - Kubernetes gerenciado
- **Traefik** - Ingress Controller moderno

---

## 📁 Estrutura do Projeto

```
demo-k8s-cloud-oci-net-fiap/
├── src/
│   └── FiapStore.Api/
│       ├── Program.cs
│       ├── FiapStore.Api.csproj
│       └── appsettings.json
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── ocir-secret.yaml
│   ├── deployment.yaml
│   ├── service.yaml              # ClusterIP (para Ingress)
│   ├── service-loadbalancer.yaml # LoadBalancer (alternativa)
│   ├── ingress.yaml              # NGINX Ingress
│   └── hpa.yaml
├── docs/
│   ├── ALUNOS-HANDS-ON.md
│   ├── COMANDOS-RAPIDOS.md
│   ├── CONSOLE-OCI-GUIDE.md
│   └── INGRESS-GUIDE.md          # Guia do Ingress Controller
├── Dockerfile
└── README.md
```

---

## 🎯 Funcionalidades da API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/health` | Health check |
| GET | `/info` | Informações do ambiente |
| GET | `/api/produtos` | Lista produtos |
| GET | `/api/produtos/{id}` | Busca por ID |
| POST | `/api/produtos` | Cria produto |
| PUT | `/api/produtos/{id}` | Atualiza produto |
| DELETE | `/api/produtos/{id}` | Remove produto |
| GET | `/swagger` | Documentação |

---

## 🛠️ Pré-requisitos

### Software Necessário

| Software | Linux | macOS | Windows |
|----------|-------|-------|---------|
| .NET 9 SDK | `sudo apt install dotnet-sdk-9.0` | `brew install dotnet` | [Download](https://dotnet.microsoft.com/download) |
| Docker | `sudo apt install docker.io` | Docker Desktop | Docker Desktop |
| OCI CLI | Script oficial | `brew install oci-cli` | Script oficial |
| kubectl | `sudo snap install kubectl` | `brew install kubectl` | `choco install kubernetes-cli` |
| Git | `sudo apt install git` | `brew install git` | `choco install git` |

---

## 🚀 Quick Start

### 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/demo-k8s-cloud-oci-net-fiap.git
cd demo-k8s-cloud-oci-net-fiap
```

### 2. Testar Localmente

```bash
cd src/FiapStore.Api
dotnet restore
dotnet run
```

### 3. Build Docker

```bash
# Linux/macOS
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load

# Windows (PowerShell)
docker buildx build --platform linux/amd64 -t fiapstore-api:latest . --load
```

### 4. Deploy no OKE

Siga o guia: **[docs/ALUNOS-HANDS-ON.md](docs/ALUNOS-HANDS-ON.md)**

---

## 📚 Documentação

| Documento | Descrição |
|-----------|-----------|
| [ALUNOS-HANDS-ON.md](docs/ALUNOS-HANDS-ON.md) | Guia completo passo a passo |
| [COMANDOS-RAPIDOS.md](docs/COMANDOS-RAPIDOS.md) | Cheat sheet de comandos |
| [CONSOLE-OCI-GUIDE.md](docs/CONSOLE-OCI-GUIDE.md) | Guia via Console OCI |
| [INGRESS-GUIDE.md](docs/INGRESS-GUIDE.md) | Configuração do Traefik Ingress |

---

## 👨‍🏫 Sobre o Curso

**FIAP POS Tech - DevOps e Arquitetura Cloud**

**Instituição:** [FIAP](https://fiap.com.br)  
**Programa:** [POS Tech](https://postech.fiap.com.br/)

---

## 📞 Contato

**Professor:** José Neto

---

<div align="center">

[⬆ Voltar ao topo](#-demo-kubernetes-na-oracle-cloud---fiap-pos-tech)

</div>
