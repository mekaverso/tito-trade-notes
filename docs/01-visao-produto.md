<div align="center">

# Visao do Produto

### TradeNotes — Plataforma de Gestao de Notas de Debito e Credito Internacional

[![Mendix](https://img.shields.io/badge/Mendix-Studio_Pro_11-0CAFFF?style=flat-square&logo=mendix&logoColor=white)](https://www.mendix.com/)
[![Sprint](https://img.shields.io/badge/Sprint-S1--S6-blue?style=flat-square)]()

</div>

---

[← Voltar ao README](../README.md) | [Proximo: Arquitetura Modular →](02-arquitetura-modular.md)

---

## 1. Contexto

O sistema atual de Notas de Debito (ND) Internacional reside em um portal **SharePoint** que sera desligado em decorrencia da separacao societaria CNH/Iveco. O **TradeNotes** substitui esse portal por uma aplicacao Mendix moderna, adicionando o modulo de **Notas de Credito (NC)** que hoje e controlado manualmente.

```mermaid
graph LR
    subgraph Cenario Atual
        A[SharePoint<br/>ND Internacional] --> B[Processo Manual<br/>NC Internacional]
        A --> C[Macros Excel<br/>PDF Generation]
    end

    subgraph TradeNotes
        D[Mendix Studio Pro 11<br/>ND + NC Unificados]
        D --> E[Mendix Workflow<br/>Aprovacao Automatica]
        D --> F[Document Template<br/>PDF Nativo]
        D --> G[Dashboard<br/>Visao Gerencial]
    end

    A -.->|Migracao| D
    B -.->|Substituicao| D

    style A fill:#dc3545,stroke:#fff,color:#fff
    style B fill:#dc3545,stroke:#fff,color:#fff
    style C fill:#dc3545,stroke:#fff,color:#fff
    style D fill:#0CAFFF,stroke:#fff,color:#fff
    style E fill:#28a745,stroke:#fff,color:#fff
    style F fill:#28a745,stroke:#fff,color:#fff
    style G fill:#28a745,stroke:#fff,color:#fff
```

> **Por que Mendix?** O SharePoint sera desligado. O TradeNotes e a solucao de substituicao construida em Mendix Studio Pro 11, aproveitando seguranca nativa, workflow engine e geracao de PDF built-in.

---

## 2. Objetivo

Construir uma aplicacao Mendix que gerencie o **ciclo de vida completo** de Notas de Debito e Credito Internacionais:

```mermaid
graph TD
    A[Criador cria nota ND/NC] --> B[Validacao de campos<br/>VAL_Note_RequiredFields]
    B --> C[Submissao para aprovacao<br/>ACT_Note_SubmitForApproval]
    C --> D[Workflow Mendix<br/>WF_NoteApproval]
    D -->|Aprovado| E[Analise Foreign Ops]
    D -->|Reprovado| F[Devolucao ao Criador]
    E --> G[Registro no SAP<br/>ACT_Note_RegisterSAP]
    G --> H[Geracao PDF<br/>Document Template]
    H --> I[Envio aos Bancos]

    style A fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style G fill:#2196F3,color:#fff
    style H fill:#9C27B0,color:#fff
```

---

## 3. Stakeholders

| Stakeholder | Papel | Interesse Principal |
|---|---|---|
| **Foreign Operations** (Adriana) | Analisa, valida e registra ND/NC | Automacao do processo manual de NC; workflow confiavel |
| **Requisitantes** (diversas areas) | Criam solicitacoes de ND/NC | Formulario intuitivo com validacoes claras |
| **Aprovadores** (gestores/diretores) | Aprovam conforme DOA | Receber notificacoes e aprovar rapidamente |
| **Trade Finance** | Recebe casos especificos | Visibilidade do pipeline |
| **Controladoria** | Valida informacoes contabeis | Dados contabeis corretos e obrigatorios |
| **TI/Plataformas** (Karine) | Mantem a plataforma | Manutenibilidade e autonomia operacional |

---

## 4. Personas

```mermaid
graph TB
    subgraph Personas do Sistema
        direction TB
        P1["🧑‍💼 Criador<br/>(Requisitante)"]
        P2["👔 Aprovador<br/>(Gestor/Diretor)"]
        P3["📊 Analista<br/>(Foreign Operations)"]
        P4["⚙️ Administrador<br/>(TI/Plataformas)"]
    end

    P1 -->|Cria ND/NC| N[Note]
    P2 -->|Aprova via Workflow| N
    P3 -->|Analisa e Registra SAP| N
    P4 -->|Gerencia Dados e Usuarios| S[Sistema]

    style P1 fill:#4CAF50,color:#fff
    style P2 fill:#FF9800,color:#fff
    style P3 fill:#9C27B0,color:#fff
    style P4 fill:#607D8B,color:#fff
```

### Persona 1 — Requisitante (Criador)
- Cria notas de debito/credito contra dealers ou fornecedores internacionais
- Precisa de **Combo Box** com autocomplete para buscar entidades cadastradas
- Nao acessa o sistema diariamente — depende de notificacoes por e-mail

### Persona 2 — Aprovador
- Aprova notas conforme tabela **DOA** (Delegation of Authority)
- Vinculado a planta/local de negocio e faixa de valor
- Utiliza **Mendix Workflow User Tasks** para aprovar/reprovar

### Persona 3 — Analista Foreign Operations
- Valida a nota completa, pode reprovar ou solicitar correcoes
- Registra no SAP e no e-Commerce
- Gera o PDF (Debt/Credit Note) via **Document Template** para envio aos bancos
- **NAO pode criar notas** (conflito de interesse — RN-02)

### Persona 4 — Administrador
- Mantem dados de referencia (paises, moedas, DOA, contas contabeis) via **Overview Pages**
- Gerencia usuarios e permissoes via **Mendix Security**

---

## 5. Nao-Escopo (Fase 1)

| Item | Status | Motivo |
|---|---|---|
| Integracao real-time com SAP | ❌ Fora do escopo | Dados cadastrados localmente em runtime |
| Integracao real-time com e-Commerce | ❌ Fora do escopo | Registro manual pelo analista |
| Modulo mercado nacional | ❌ Fora do escopo | Apenas internacional |
| Migracao dados historicos SharePoint | ❌ Fora do escopo | Novo sistema, dados limpos |
| App nativo mobile | ❌ Fora do escopo | Apenas Responsive Web |

---

## 6. Metricas do Projeto

```mermaid
pie title Distribuicao de Energy por Entregavel
    "E1 - Identidade" : 13
    "E2 - Dados Mestres" : 34
    "E3 - Gestao Notas" : 55
    "E4 - Workflow" : 29
    "E5 - PDF" : 16
    "E6 - Notificacoes" : 21
    "E7 - Dashboard" : 18
    "E8 - Admin" : 26
```

| Metrica | Valor |
|---|---|
| Entregaveis | **8** |
| Items de Backlog | **26** |
| Modulos Mendix | **10** |
| Energy Total | **212** |
| Sprints Estimadas | **6** |

---

[← Voltar ao README](../README.md) | [Proximo: Arquitetura Modular →](02-arquitetura-modular.md)
