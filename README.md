<div align="center">

# TradeNotes

### Plataforma de Gestao de Notas de Debito e Credito Internacional

**CNH Industrial** | Mendix Studio Pro 11

[![Mendix](https://img.shields.io/badge/Mendix-Studio_Pro_11-0CAFFF?style=for-the-badge&logo=mendix&logoColor=white)](https://www.mendix.com/)
[![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=for-the-badge)]()
[![Docs](https://img.shields.io/badge/Docs-Completa-green?style=for-the-badge&logo=markdown&logoColor=white)]()

</div>

---

## Sobre o Projeto

O **TradeNotes** substitui o portal SharePoint de Notas de Debito Internacional (ND) por uma aplicacao Mendix moderna, adicionando o modulo de Notas de Credito (NC) que hoje e controlado manualmente.

> **Contexto:** O SharePoint sera desligado em decorrencia da separacao societaria CNH/Iveco. O TradeNotes e a solucao de substituicao construida em Mendix Studio Pro 11.

```mermaid
graph LR
    A[SharePoint<br/>Sistema Legado] -->|Migracao| B[TradeNotes<br/>Mendix Studio Pro 11]
    B --> C[ND Internacional<br/>Nota de Debito]
    B --> D[NC Internacional<br/>Nota de Credito]
    B --> E[Workflow de<br/>Aprovacao]
    B --> F[Geracao de<br/>PDF]

    style A fill:#dc3545,stroke:#fff,color:#fff
    style B fill:#0CAFFF,stroke:#fff,color:#fff
    style C fill:#28a745,stroke:#fff,color:#fff
    style D fill:#28a745,stroke:#fff,color:#fff
    style E fill:#ffc107,stroke:#333,color:#333
    style F fill:#17a2b8,stroke:#fff,color:#fff
```

---

## Navegacao da Documentacao

| # | Documento | Descricao |
|---|---|---|
| 1 | [Visao do Produto](docs/01-visao-produto.md) | Contexto, stakeholders, personas e escopo |
| 2 | [Arquitetura Modular Mendix](docs/02-arquitetura-modular.md) | Modulos, comunicacao inter-modulos e seguranca |
| 3 | [Modelo de Dominio](docs/03-modelo-dominio.md) | Entidades, associacoes, enumeracoes e regras |
| 4 | [Estrategia de Testes](docs/04-estrategia-testes.md) | Unit Testing, piramide de testes e catalogo |
| 5 | [Mapa de Entregaveis](docs/05-mapa-entregaveis.md) | Roadmap, dependencias e visao geral |
| | **Entregaveis** | |
| 6 | [E1 — Identidade e Acesso](docs/entregaveis/E1-identidade-acesso.md) | Login, RBAC, perfis |
| 7 | [E2 — Dados Mestres](docs/entregaveis/E2-dados-mestres.md) | CRUD referencia, DOA, autocomplete |
| 8 | [E3 — Gestao de Notas](docs/entregaveis/E3-gestao-notas.md) | Formulario ND/NC, listagem, detalhe, anexos |
| 9 | [E4 — Workflow de Aprovacao](docs/entregaveis/E4-workflow-aprovacao.md) | Submissao, aprovacao, acoes do analista |
| 10 | [E5 — Geracao de PDF](docs/entregaveis/E5-geracao-pdf.md) | Document Templates, Debt/Credit Note |
| 11 | [E6 — Notificacoes](docs/entregaveis/E6-notificacoes.md) | In-app, e-mail, templates |
| 12 | [E7 — Dashboard](docs/entregaveis/E7-dashboard.md) | Estatisticas, graficos, acoes pendentes |
| 13 | [E8 — Administracao](docs/entregaveis/E8-administracao.md) | Painel admin, usuarios, DOA |
| | **Complementares** | |
| 14 | [Glossario Ubiquo](docs/glossario.md) | Termos do dominio + artefatos Mendix |
| 15 | [Apendices](docs/apendices.md) | RBAC, transicoes, catalogo de artefatos |

---

## Visao Geral da Arquitetura

```mermaid
C4Context
    title TradeNotes — Diagrama de Contexto

    Person(criador, "Criador", "Cria notas ND/NC")
    Person(aprovador, "Aprovador", "Aprova conforme DOA")
    Person(analista, "Analista", "Foreign Operations")
    Person(admin, "Admin", "Gerencia plataforma")

    System(tradenotes, "TradeNotes", "Mendix Studio Pro 11")

    System_Ext(smtp, "Servidor SMTP", "Envio de e-mails")
    System_Ext(bancos, "Bancos", "Santander, Bradesco, JP Morgan")

    Rel(criador, tradenotes, "Cria e submete notas")
    Rel(aprovador, tradenotes, "Aprova/reprova notas")
    Rel(analista, tradenotes, "Analisa, registra SAP, gera PDF")
    Rel(admin, tradenotes, "Gerencia dados e usuarios")
    Rel(tradenotes, smtp, "Envia e-mails de workflow")
    Rel(analista, bancos, "Envia PDF (Debt/Credit Note)")
```

---

## Arquitetura Modular

```mermaid
block-beta
    columns 3

    block:identity["TN_Identity"]:1
        id1["UserProfile"]
        id2["Security"]
        id3["Login Page"]
    end

    block:masterdata["TN_MasterData"]:1
        md1["Country / Currency"]
        md2["DealerSupplier"]
        md3["DOA / Accounts"]
    end

    block:core["TN_Core"]:1
        co1["Note"]
        co2["Attachment"]
        co3["StatusHistory"]
    end

    block:workflow["TN_Workflow"]:1
        wf1["WF_NoteApproval"]
        wf2["User Tasks"]
        wf3["State Machine"]
    end

    block:documents["TN_Documents"]:1
        dc1["DT_DebtNote"]
        dc2["DT_CreditNote"]
        dc3["PDF Generation"]
    end

    block:notifications["TN_Notifications"]:1
        nt1["Notification"]
        nt2["Email Service"]
        nt3["Polling"]
    end

    block:dashboard["TN_Dashboard"]:1
        db1["Stats NPE"]
        db2["Charts"]
        db3["Home Page"]
    end

    block:admin["TN_Admin"]:1
        ad1["Overview Pages"]
        ad2["User Mgmt"]
        ad3["DOA Mgmt"]
    end

    block:commons["TN_Commons"]:1
        cm1["Enumerations"]
        cm2["Layouts / Snippets"]
        cm3["Constants / Rules"]
    end

    style identity fill:#4CAF50,color:#fff
    style masterdata fill:#2196F3,color:#fff
    style core fill:#F44336,color:#fff
    style workflow fill:#FF9800,color:#fff
    style documents fill:#9C27B0,color:#fff
    style notifications fill:#00BCD4,color:#fff
    style dashboard fill:#607D8B,color:#fff
    style admin fill:#795548,color:#fff
    style commons fill:#9E9E9E,color:#fff
```

---

## Resumo Quantitativo

| Metrica | Valor |
|---|---|
| Entregaveis | **8** |
| Items de Backlog | **26** |
| Modulos Mendix | **10** |
| Entidades Persistable | **14** |
| Entidades NPE | **6** |
| Enumeracoes | **5** |
| Microflows | **~60** |
| Nanoflows | **~15** |
| Pages | **~20** |
| Document Templates | **2** |
| Workflows | **1** |
| Testes Unitarios | **45** |
| Energy Total | **212** |

---

## Stack Tecnologica

| Componente | Tecnologia |
|---|---|
| Plataforma | Mendix Studio Pro 11 |
| Frontend | Mendix Responsive Web (React-based widgets) |
| Backend | Mendix Runtime (Java-based) |
| Banco de Dados | PostgreSQL (Mendix Cloud) |
| PDF | Document Template (nativo Mendix) |
| E-mail | Email Connector (Marketplace) |
| Workflow | Mendix Workflow Engine |
| Testes | Unit Testing Module (Marketplace) |
| Graficos | Charts Widget (Marketplace) |
| Versionamento | Mendix Team Server (Git) |

---

<div align="center">

**TradeNotes v2.0** | Mendix Studio Pro 11 | CNH Industrial

Documentacao gerada em 26/02/2026

</div>
