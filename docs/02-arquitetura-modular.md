<div align="center">

# Arquitetura Modular Mendix

### TradeNotes — Modulos, Comunicacao Inter-Modulos e Seguranca

[![Modulos](https://img.shields.io/badge/Modulos-10-blue?style=flat-square)]()
[![DDD](https://img.shields.io/badge/DDD-Bounded_Contexts-orange?style=flat-square)]()
[![Security](https://img.shields.io/badge/Security-Production_Level-green?style=flat-square)]()

</div>

---

[← Voltar ao README](../README.md) | [Anterior: Visao do Produto](01-visao-produto.md) | [Proximo: Modelo de Dominio →](03-modelo-dominio.md)

---

## 1. Principios Arquiteturais

A aplicacao segue a abordagem **Mendix Module-Based Architecture** alinhada com conceitos DDD:

- **Modularizacao por Bounded Context** — cada modulo Mendix corresponde a um contexto de dominio
- **Encapsulamento** — cada modulo possui seu proprio Domain Model, Microflows, Pages e Security
- **Comunicacao Inter-Modulos** — via associacoes cross-module, chamadas de microflow explicitas e Event Handlers
- **Seguranca em Camadas** — App Security (Production), User Roles, Module Roles, Entity Access Rules
- **Reutilizacao** — Snippets e Building Blocks compartilhados no modulo Commons

---

## 2. Mapa de Modulos

```mermaid
block-beta
    columns 3

    block:identity["🔐 TN_Identity"]:1
        id1["UserProfile"]
        id2["Security"]
        id3["Login Page"]
    end

    block:masterdata["📋 TN_MasterData"]:1
        md1["Country / Currency"]
        md2["DealerSupplier"]
        md3["DOA / Accounts"]
    end

    block:core["📝 TN_Core"]:1
        co1["Note"]
        co2["Attachment"]
        co3["StatusHistory"]
    end

    block:workflow["⚡ TN_Workflow"]:1
        wf1["WF_NoteApproval"]
        wf2["User Tasks"]
        wf3["State Machine"]
    end

    block:documents["📄 TN_Documents"]:1
        dc1["DT_DebtNote"]
        dc2["DT_CreditNote"]
        dc3["PDF Generation"]
    end

    block:notifications["🔔 TN_Notifications"]:1
        nt1["Notification"]
        nt2["Email Service"]
        nt3["Polling"]
    end

    block:dashboard["📊 TN_Dashboard"]:1
        db1["Stats NPE"]
        db2["Charts"]
        db3["Home Page"]
    end

    block:admin["⚙️ TN_Admin"]:1
        ad1["Overview Pages"]
        ad2["User Mgmt"]
        ad3["DOA Mgmt"]
    end

    block:commons["🧩 TN_Commons"]:1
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

## 3. Descricao dos Modulos

| Modulo | Responsabilidade | Entidades Principais | Dependencias |
|---|---|---|---|
| **TN_Commons** | Layouts, navegacao, snippets, enumeracoes, constantes | `Enum_NoteType`, `Enum_NoteStatus`, `Enum_ApplicationMode` | Nenhuma |
| **TN_Identity** | Autenticacao, extensao de `System.User`, perfis | `UserProfile` (gen. `System.User`) | TN_Commons |
| **TN_MasterData** | Entidades de referencia (dados mestres) | `Country`, `Currency`, `PartnerCompany`, `BusinessLocation`, `DealerSupplier`, `Account`, `DOA`, `BankDetail`, `ProfitCenter`, `CostCenter` | TN_Identity, TN_Commons |
| **TN_Core** | Dominio central: notas ND/NC, anexos, historico | `Note`, `Attachment`, `StatusHistory` | TN_Identity, TN_MasterData, TN_Commons |
| **TN_Workflow** | Workflow Mendix de aprovacao, maquina de estados | Workflow `WF_NoteApproval`, User Tasks | TN_Core, TN_Identity |
| **TN_Documents** | Geracao de PDF via Document Template | `DT_DebtNote`, `DT_CreditNote` | TN_Core |
| **TN_Notifications** | Notificacoes in-app e por e-mail | `Notification`, Templates de e-mail | TN_Core, TN_Identity |
| **TN_Dashboard** | Dashboard, estatisticas, relatorios | NPEs para agregacao | TN_Core |
| **TN_Admin** | Interface de administracao de dados mestres e usuarios | Consome entidades de outros modulos | TN_MasterData, TN_Identity |
| **TN_Tests** | Testes unitarios automatizados | Test data factories | Todos |

---

## 4. Comunicacao Inter-Modulos

```mermaid
graph TB
    subgraph TN_Core
        Note[Note<br/>Aggregate Root]
    end

    subgraph TN_MasterData
        Country[Country]
        Currency[Currency]
        DS[DealerSupplier]
        DOA[DOA]
    end

    subgraph TN_Identity
        UP[UserProfile]
    end

    subgraph TN_Workflow
        WF[WF_NoteApproval]
    end

    subgraph TN_Notifications
        Notif[Notification]
        Email[Email Service]
    end

    subgraph TN_Documents
        PDF[Document Template]
    end

    Note -->|Association| Country
    Note -->|Association| Currency
    Note -->|Association| DS
    Note -->|Association| UP
    Note -->|"SUB_DOA_ResolveApprover<br/>(Microflow Call)"| DOA
    Note -->|"ACE_Note_HandleStatusChange<br/>(After Commit Event)"| Notif
    Note -->|"SUB_Email_SendWorkflow<br/>(Microflow Call)"| Email
    Note -->|"ACT_Note_GeneratePDF<br/>(Microflow Call)"| PDF
    WF -->|"User Task<br/>UT_ApproveNote"| Note

    style Note fill:#F44336,color:#fff
    style WF fill:#FF9800,color:#fff
    style Notif fill:#00BCD4,color:#fff
    style PDF fill:#9C27B0,color:#fff
```

### Padroes de Comunicacao

| Padrao | Uso | Exemplo |
|---|---|---|
| **Associacao Cross-Module** | Referencias diretas entre entidades de modulos diferentes | `Note` → `TN_MasterData.Country` |
| **Microflow Call** | Um modulo invoca logica encapsulada de outro | `TN_Core` chama `TN_MasterData.SUB_DOA_ResolveApprover` |
| **Event Handler** | Logica disparada automaticamente after commit/delete | `TN_Core.Note` after commit → `TN_Notifications.SUB_CreateNotification` |
| **Scheduled Event** | Processamento periodico | `TN_Notifications.SE_CheckPendingNotifications` (60s) |
| **Workflow** | Orquestracao de aprovacao multi-step | `TN_Workflow.WF_NoteApproval` com User Tasks |

---

## 5. Mendix Security Configuration

**Nivel de Seguranca:** `Production`

```mermaid
graph TD
    subgraph App Security
        direction TB
        AS[App Security<br/>Nivel: Production]
    end

    subgraph User Roles
        UR1[Criador]
        UR2[Aprovador]
        UR3[Analista]
        UR4[Admin]
    end

    subgraph Module Roles por Modulo
        MR1[TN_Core.Creator]
        MR2[TN_Core.Approver]
        MR3[TN_Core.Analyst]
        MR4[TN_Core.Admin]
    end

    AS --> UR1 & UR2 & UR3 & UR4
    UR1 -->|mapeia| MR1
    UR2 -->|mapeia| MR2
    UR3 -->|mapeia| MR3
    UR4 -->|mapeia| MR4

    style AS fill:#1a365d,color:#fff
    style UR1 fill:#4CAF50,color:#fff
    style UR2 fill:#FF9800,color:#fff
    style UR3 fill:#9C27B0,color:#fff
    style UR4 fill:#607D8B,color:#fff
```

| User Role | Module Roles | Descricao |
|---|---|---|
| `Criador` | Identity.User, MasterData.Reader, Core.Creator, Notifications.User, Dashboard.User | Cria e gerencia suas notas |
| `Aprovador` | Identity.User, MasterData.Reader, Core.Approver, Workflow.Approver, Notifications.User, Dashboard.User | Aprova notas conforme DOA |
| `Analista` | Identity.User, MasterData.Reader, Core.Analyst, Workflow.Analyst, Documents.Generator, Notifications.User, Dashboard.FullAccess, Admin.DataManager | Analisa, registra SAP, gera PDF |
| `Admin` | Todos com FullAccess | Acesso total a plataforma |

---

## 6. Convencoes de Nomenclatura Mendix

| Artefato | Convencao | Exemplo |
|---|---|---|
| **Modulo** | `TN_{NomeContexto}` | `TN_Core`, `TN_MasterData` |
| **Entidade** | `PascalCase` | `Note`, `DealerSupplier` |
| **Atributo** | `PascalCase` | `NoteType`, `CreatedAt` |
| **Associacao** | `{Entidade}_{EntidadeRelacionada}` | `Note_Country`, `Note_DealerSupplier` |
| **Enumeracao** | `Enum_{Nome}` | `Enum_NoteType`, `Enum_NoteStatus` |
| **Microflow** | `{Prefixo}_{Contexto}_{Acao}` | `ACT_Note_Create`, `SUB_DOA_ResolveApprover` |
| **Nanoflow** | `NFO_{Contexto}_{Acao}` | `NFO_Note_ValidateFields` |
| **Page** | `{Contexto}_{Funcao}` | `Note_Create`, `Note_List` |
| **Snippet** | `SNP_{Contexto}_{Conteudo}` | `SNP_Note_StatusBadge` |
| **Document Template** | `DT_{Nome}` | `DT_DebtNote`, `DT_CreditNote` |
| **Workflow** | `WF_{Nome}` | `WF_NoteApproval` |
| **Constant** | `CONST_{Nome}` | `CONST_SMTPHost`, `CONST_ClosingDay` |
| **Rule** | `RULE_{Condicao}` | `RULE_IsWithinPeriod` |
| **Test Microflow** | `TEST_{Modulo}_{Cenario}` | `TEST_Core_CreateNoteValid` |

### Prefixos de Microflow

| Prefixo | Tipo | Descricao |
|---|---|---|
| `ACT_` | Action | Chamado por botao de pagina |
| `SUB_` | Sub-microflow | Reutilizavel, chamado por outros microflows |
| `VAL_` | Validation | Retorna Boolean |
| `DS_` | Data Source | Data source para Data View ou List View |
| `ACE_` | After Commit Event | Event Handler after commit |
| `BCE_` | Before Commit Event | Event Handler before commit |
| `ON_` | On Change | Chamado por evento on-change de widget |
| `TEST_` | Teste | Microflow de teste unitario |

---

[← Voltar ao README](../README.md) | [Anterior: Visao do Produto](01-visao-produto.md) | [Proximo: Modelo de Dominio →](03-modelo-dominio.md)
