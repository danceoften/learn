# 4. Cloud (Azure & GCP), Security, Container & DevOps

[← Torna al Catalogo](../README.md)

Percorsi pratici per portare applicazioni in produzione in sicurezza: dal controllo di versione con Git fino a Docker, Kubernetes, pipeline CI/CD e Microsoft Azure Security.

---

## Percorso 4.1 — Git, CI/CD & DevOps Workflow (*DevOps Engineer*)

**Target:** Team di sviluppo e operations.  
**Obiettivo:** Standardizzare il ciclo di rilascio del software con Git e pipeline automatizzate, coprendo i temi chiave del percorso **DevOps Engineer**.

### Moduli
1. **Git Avanzato & Strategie di Branching**
   - Commit atomici, branching, merge, rebase e risoluzione conflitti
   - Strategie di team: **GitFlow** vs **Trunk-Based Development**, Pull Request e Code Review
2. **Continuous Integration & Continuous Delivery (CI/CD)**
   - Build, test automatici e pubblicazione artefatti (`dotnet build`, `dotnet test`, `dotnet publish`)
   - Pipeline YAML su **Azure DevOps** e **GitHub Actions**
   - Gestione ambienti (Dev, Test, Staging, Production) e Azure Boards

---

## Percorso 4.2 — Docker, Containerizzazione & Kubernetes

**Target:** Sviluppatori, sistemisti e DevOps engineer.  
**Obiettivo:** Containerizzare applicazioni e orchestrarle in ambienti scalabili.

### Moduli
1. **Docker & Containerizzazione**
   - Immagini, container, volumi e reti virtuali
   - Scrittura di `Dockerfile` multi-stage ottimizzati e orchestrazione locale con `docker-compose`
2. **Introduzione a Kubernetes & Microservizi**
   - Architettura di un cluster Kubernetes: Pod, Deployment, Service, ConfigMap e Secret
   - Scalabilità, health check, rolling update e pattern per architetture a microservizi

---

## Percorso 4.3 — Developing Solutions for Microsoft Azure & Cloud Security

**Target:** Sviluppatori Cloud, Cloud Engineer e System Administrator.  
**Obiettivo:** Sviluppare applicazioni e API su Microsoft Azure (percorso **Developing Solutions for Microsoft Azure**), governando accessi, segreti e continuità operativa.

### Moduli
1. **Fondamenti Cloud & Governance Azure**
   - Modelli IaaS, PaaS, SaaS; deploy pubblico, privato e ibrido
   - Shell (Azure CLI / PowerShell) vs Azure Portal
   - Controllo degli accessi basato sui ruoli (**RBAC**) e modello di responsabilità condivisa
2. **Sicurezza Cloud, Segreti e Continuità Operativa**
   - Gestione sicura di configurazioni, certificati e segreti con **Azure Key Vault**
   - Sicurezza di rete, protezione dei dati, backup e disaster recovery (**RPO** / **RTO**)
   - Strategia di migrazione al cloud (Rehost, Replatform, Refactor)

---

## Percorso 4.4 — Google Cloud Platform (Professional Cloud Architect)

**Target:** Cloud Architect, Solution Architect e Team Infrastructure.  
**Obiettivo:** Progettare architetture scalabili, resilienti e sicure su Google Cloud Platform seguendo le best practice del percorso **Professional Cloud Architect**.

### Moduli
1. **Architettura & Design su Google Cloud**
   - Progettazione di soluzioni multi-tier, scalabilità, affidabilità e ottimizzazione costi
   - Scelta dei servizi di compute, storage e database su GCP
2. **Rete, Sicurezza & Operations**
   - VPC, Cloud Load Balancing, IAM & Governance su GCP
   - Monitoraggio, logging, affidabilità operativa e gestione delle migrazioni cloud
