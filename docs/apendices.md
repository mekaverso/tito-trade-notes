<div align="center">

# Apendices

### TradeNotes — RBAC, Transicoes, Catalogo de Artefatos

[![RBAC](https://img.shields.io/badge/RBAC-4_Roles-blue?style=flat-square)]()
[![Artefatos](https://img.shields.io/badge/Artefatos-~180-green?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-9_Estados-orange?style=flat-square)]()
[![Mendix](https://img.shields.io/badge/Mendix-Studio_Pro_11-0CAFFF?style=flat-square&logo=mendix&logoColor=white)](https://www.mendix.com/)

</div>

---

[<< Anterior: Glossario](glossario.md) | [Voltar ao README >>](../README.md)

---

## Apendice A — Matriz RBAC (Role-Based Access Control)

### A.1. Visao Geral de Permissoes

| Acao | Criador | Aprovador | Analista | Admin |
|---|:---:|:---:|:---:|:---:|
| Login no sistema | V | V | V | V |
| Criar nota (ND/NC) | V | -- | -- | V |
| Editar nota (rascunho/reprovada) | V | -- | -- | V |
| Visualizar nota | Proprias | Atribuidas + Proprias | Todas | Todas |
| Submeter para aprovacao | V | -- | -- | V |
| Aprovar nota | -- | V | -- | -- |
| Reprovar nota | -- | V | V | -- |
| Acoes Foreign (mudar status) | -- | -- | V | -- |
| Registrar no SAP | -- | -- | V | -- |
| Gerar PDF (Debt/Credit Note) | V (proprias aprovadas) | -- | V | V |
| Visualizar Dashboard | V | V | V (completo) | V (completo) |
| Acesso ao painel Admin | -- | -- | -- | V |
| Gerenciar usuarios | -- | -- | -- | V |

> **Legenda:** V = Permitido | -- = Nao permitido

### A.2. Mapeamento User Roles para Module Roles

```mermaid
graph LR
    subgraph User Roles
        CR[Criador]
        AP[Aprovador]
        AN[Analista]
        AD[Admin]
    end

    subgraph Module Roles
        IU[Identity.User]
        MR[MasterData.Reader]
        CC[Core.Creator]
        CA[Core.Approver]
        CAN[Core.Analyst]
        CAD[Core.Admin]
        WA[Workflow.Approver]
        WAN[Workflow.Analyst]
        DG[Documents.Generator]
        NU[Notifications.User]
        DU[Dashboard.User]
        DF[Dashboard.FullAccess]
        ADM[Admin.DataManager]
    end

    CR --> IU & MR & CC & NU & DU
    AP --> IU & MR & CA & WA & NU & DU
    AN --> IU & MR & CAN & WAN & DG & NU & DF & ADM
    AD --> IU & MR & CAD & DG & NU & DF & ADM

    style CR fill:#4CAF50,color:#fff
    style AP fill:#FF9800,color:#fff
    style AN fill:#9C27B0,color:#fff
    style AD fill:#607D8B,color:#fff
```

### A.3. Entity Access Rules — Note

| Module Role | Create | Read | Write | Delete | XPath Constraint |
|---|:---:|:---:|:---:|:---:|---|
| `Core.Creator` | V | V | V | -- | `[TN_Core.Note_Creator = '[%CurrentUser%]']` |
| `Core.Approver` | -- | V | V | -- | `[TN_Core.Note_Approver = '[%CurrentUser%]']` |
| `Core.Analyst` | -- | V | V | -- | Sem restricao (todas as notas) |
| `Core.Admin` | V | V | V | V | Sem restricao (todas as notas) |

---

## Apendice B — Transicoes de Status

### B.1. Diagrama de Transicoes

```mermaid
stateDiagram-v2
    [*] --> NovaSolicitacao : Criar Nota

    NovaSolicitacao --> WorkflowAprovador : Submeter (Criador)
    NovaSolicitacao --> ForaPeriodo : Dia > 25 (Automatico)

    WorkflowAprovador --> AnaliseForeign : Aprovar (Aprovador)
    WorkflowAprovador --> Reprovado : Reprovar (Aprovador)

    AnaliseForeign --> AprovadoRegistro : Aprovar Registro (Analista)
    AnaliseForeign --> Reprovado : Reprovar (Analista)
    AnaliseForeign --> EnviadoTradeFinance : Enviar TF (Analista)
    AnaliseForeign --> PendenciaContabil : Pendencia (Analista)

    AprovadoRegistro --> RegistradoSAP : Registrar (Analista)

    Reprovado --> WorkflowAprovador : Resubmeter (Criador)

    EnviadoTradeFinance --> AnaliseForeign : Retornar (Analista)
    EnviadoTradeFinance --> AprovadoRegistro : Aprovar (Analista)

    PendenciaContabil --> AnaliseForeign : Retornar (Analista)
    PendenciaContabil --> AprovadoRegistro : Aprovar (Analista)

    ForaPeriodo --> AnaliseForeign : Resgatar (Analista)

    RegistradoSAP --> [*] : Estado Final
```

### B.2. Tabela de Transicoes Detalhada

| # | Status Atual | Transicoes Permitidas | Microflow | Quem Executa |
|---|---|---|---|---|
| T-01 | `NovaSolicitacao` | `WorkflowAprovador` | `ACT_Note_SubmitForApproval` | Criador |
| T-02 | `NovaSolicitacao` | `ForaPeriodo` | `BCE_Note_SetTimestamps` + `RULE_IsWithinPeriod` | Sistema (automatico) |
| T-03 | `WorkflowAprovador` | `AnaliseForeign` | `ACT_Note_Approve` | Aprovador (via Workflow User Task) |
| T-04 | `WorkflowAprovador` | `Reprovado` | `ACT_Note_Reject` | Aprovador (via Workflow User Task) |
| T-05 | `AnaliseForeign` | `AprovadoRegistro` | `ACT_Note_ChangeStatus` | Analista |
| T-06 | `AnaliseForeign` | `Reprovado` | `ACT_Note_Reject` | Analista |
| T-07 | `AnaliseForeign` | `EnviadoTradeFinance` | `ACT_Note_ChangeStatus` | Analista |
| T-08 | `AnaliseForeign` | `PendenciaContabil` | `ACT_Note_ChangeStatus` | Analista |
| T-09 | `AprovadoRegistro` | `RegistradoSAP` | `ACT_Note_RegisterSAP` | Analista |
| T-10 | `Reprovado` | `WorkflowAprovador` | `ACT_Note_SubmitForApproval` | Criador (resubmissao) |
| T-11 | `EnviadoTradeFinance` | `AnaliseForeign` | `ACT_Note_ChangeStatus` | Analista |
| T-12 | `EnviadoTradeFinance` | `AprovadoRegistro` | `ACT_Note_ChangeStatus` | Analista |
| T-13 | `PendenciaContabil` | `AnaliseForeign` | `ACT_Note_ChangeStatus` | Analista |
| T-14 | `PendenciaContabil` | `AprovadoRegistro` | `ACT_Note_ChangeStatus` | Analista |
| T-15 | `ForaPeriodo` | `AnaliseForeign` | `ACT_Note_ChangeStatus` | Analista (resgate) |
| T-16 | `RegistradoSAP` | -- (estado final) | -- | -- |

> **Nota:** Todas as transicoes sao validadas por `VAL_Note_ValidateTransition` e registradas automaticamente no `StatusHistory` via `ACE_Note_HandleStatusChange`.

---

## Apendice C — Resumo Quantitativo

### C.1. Metricas por Entregavel

| Entregavel | Items de Backlog | Energy | BI Medio | UI Medio | ROE Medio | Modulo Principal |
|---|:---:|:---:|:---:|:---:|:---:|---|
| E1 — Identidade e Acesso | 3 | 13 | 7.0 | 6.7 | 1.53 | TN_Identity, TN_Commons |
| E2 — Dados Mestres | 4 | 34 | 7.5 | 6.8 | 0.94 | TN_MasterData |
| E3 — Gestao de Notas | 5 | 55 | 7.4 | 8.2 | 0.88 | TN_Core |
| E4 — Workflow de Aprovacao | 4 | 29 | 9.3 | 7.5 | 1.63 | TN_Workflow |
| E5 — Geracao de PDF | 2 | 16 | 6.5 | 7.0 | 1.01 | TN_Documents |
| E6 — Notificacoes | 3 | 21 | 5.7 | 7.3 | 0.78 | TN_Notifications |
| E7 — Dashboard | 2 | 18 | 5.0 | 6.0 | 0.63 | TN_Dashboard |
| E8 — Administracao | 3 | 26 | 7.3 | 5.3 | 0.98 | TN_Admin |
| **TOTAL** | **26** | **212** | **7.0** | **6.9** | **1.05** | **10 modulos** |

### C.2. Distribuicao Visual

```mermaid
pie title Distribuicao de Energy por Entregavel
    "E1 - Identidade (13)" : 13
    "E2 - Dados Mestres (34)" : 34
    "E3 - Gestao Notas (55)" : 55
    "E4 - Workflow (29)" : 29
    "E5 - PDF (16)" : 16
    "E6 - Notificacoes (21)" : 21
    "E7 - Dashboard (18)" : 18
    "E8 - Admin (26)" : 26
```

---

## Apendice D — Catalogo de Artefatos Mendix

### D.1. Resumo por Tipo de Artefato

| Tipo | Quantidade | Exemplos |
|---|:---:|---|
| **Modulos** | 10 | `TN_Commons`, `TN_Identity`, `TN_MasterData`, `TN_Core`, `TN_Workflow`, `TN_Documents`, `TN_Notifications`, `TN_Dashboard`, `TN_Admin`, `TN_Tests` |
| **Entidades Persistable** | 14 | `Note`, `Attachment`, `StatusHistory`, `UserProfile`, `Country`, `Currency`, `DealerSupplier`, `PartnerCompany`, `BusinessLocation`, `Account`, `DOA`, `BankDetail`, `ProfitCenter`, `CostCenter` |
| **Entidades NPE** | 6 | `NPE_NoteFilter`, `NPE_DashboardStats`, `NPE_DealerSearch`, `NPE_ReportParams`, `NPE_ImportData`, `NPE_ExportData` |
| **Enumeracoes** | 5 | `Enum_NoteType`, `Enum_NoteStatus`, `Enum_ApplicationMode`, `Enum_DealerSupplierType`, `Enum_AccountType` |
| **Microflows** | ~60 | `ACT_Note_Create`, `ACT_Note_SubmitForApproval`, `SUB_DOA_ResolveApprover`, `VAL_Note_RequiredFields`, `DS_DealerSupplier_Search`, `ACE_Note_HandleStatusChange`, `BCE_Note_SetTimestamps` |
| **Nanoflows** | ~15 | `NFO_Note_ValidateFields`, `NFO_Note_OnChangePartnerCompany`, `NFO_Note_OnChangeDealerSupplier`, `NFO_Note_ToggleAccountFields` |
| **Pages** | ~20 | `Note_Create`, `Note_List`, `Note_Detail`, `Note_Edit`, `Dashboard_Home`, `Admin_Overview`, `Login_Page` |
| **Snippets** | ~8 | `SNP_Note_StatusBadge`, `SNP_Note_Summary`, `SNP_Header_Navigation`, `SNP_Footer`, `SNP_Notification_Bell`, `SNP_User_Info` |
| **Document Templates** | 2 | `DT_DebtNote`, `DT_CreditNote` |
| **Workflows** | 1 | `WF_NoteApproval` |
| **Constants** | 10 | `CONST_ClosingDay`, `CONST_MaxFileSize`, `CONST_MaxFilesPerUpload`, `CONST_NotificationPollingInterval`, `CONST_PaginationSize`, `CONST_SMTPHost`, `CONST_SMTPPort`, `CONST_SystemEmailFrom`, `CONST_AppName`, `CONST_SupportEmail` |
| **Rules** | 3 | `RULE_IsWithinPeriod`, `RULE_CanEditNote`, `RULE_CanSubmitNote` |
| **Scheduled Events** | 1 | `SE_CheckPendingNotifications` |
| **Test Microflows** | 45 | `TEST_Core_CreateNoteND_Valid`, `TEST_Workflow_SubmitForApproval_Valid`, `TEST_Rules_IsWithinPeriod_Day25`, `FAC_CreateTestNote` |

### D.2. Distribuicao de Artefatos por Modulo

```mermaid
graph TD
    subgraph TN_Commons
        C1[5 Enumeracoes]
        C2[10 Constants]
        C3[3 Rules]
        C4[Layouts + Snippets]
    end

    subgraph TN_Identity
        I1[1 Entidade: UserProfile]
        I2[Login Page]
        I3[Security Config]
    end

    subgraph TN_MasterData
        M1[8 Entidades Persistable]
        M2[~10 Microflows]
        M3[Overview Pages]
    end

    subgraph TN_Core
        CO1[3 Entidades: Note, Attachment, StatusHistory]
        CO2[~20 Microflows]
        CO3[~8 Nanoflows]
        CO4[5 Pages]
    end

    subgraph TN_Workflow
        W1[1 Workflow: WF_NoteApproval]
        W2[User Tasks]
        W3[~8 Microflows]
    end

    subgraph TN_Documents
        D1[2 Document Templates]
        D2[~5 Microflows]
    end

    subgraph TN_Notifications
        N1[1 Entidade: Notification]
        N2[1 Scheduled Event]
        N3[~5 Microflows]
    end

    subgraph TN_Dashboard
        DB1[NPEs para Agregacao]
        DB2[Charts Widgets]
        DB3[Home Page]
    end

    subgraph TN_Admin
        A1[Overview Pages]
        A2[User Management]
        A3[DOA Management]
    end

    subgraph TN_Tests
        T1[45 Test Microflows]
        T2[4 Factories]
        T3[1 Teardown]
    end

    style TN_Commons fill:#9E9E9E,color:#fff
    style TN_Identity fill:#4CAF50,color:#fff
    style TN_MasterData fill:#2196F3,color:#fff
    style TN_Core fill:#F44336,color:#fff
    style TN_Workflow fill:#FF9800,color:#fff
    style TN_Documents fill:#9C27B0,color:#fff
    style TN_Notifications fill:#00BCD4,color:#fff
    style TN_Dashboard fill:#607D8B,color:#fff
    style TN_Admin fill:#795548,color:#fff
    style TN_Tests fill:#E91E63,color:#fff
```

---

## Apendice E — Componentes do Marketplace

| Componente | Versao | Uso no TradeNotes | Link |
|---|---|---|---|
| **Unit Testing** | 8.x+ | Execucao de 45 testes unitarios automatizados (prefixo `TEST_`). Descoberta automatica de microflows de teste. | [Marketplace](https://marketplace.mendix.com/link/component/390) |
| **Email Connector** | 4.x+ | Envio de e-mails de workflow (aprovacao, reprovacao, mudanca de status). Utilizado pelo `SUB_Email_SendWorkflow`. | [Marketplace](https://marketplace.mendix.com/link/component/120739) |
| **Charts** | 4.x+ | Graficos no Dashboard (distribuicao por status, volume mensal, tempo medio). Widgets Bar Chart, Pie Chart, Line Chart. | [Marketplace](https://marketplace.mendix.com/link/component/105695) |
| **Microflow Timer** | 5.x+ | Polling periodico para notificacoes in-app. Configurado com `CONST_NotificationPollingInterval` (60s). | [Marketplace](https://marketplace.mendix.com/link/component/27) |

### Diagrama de Dependencias do Marketplace

```mermaid
graph LR
    MP[Mendix Marketplace] --> UT[Unit Testing]
    MP --> EC[Email Connector]
    MP --> CH[Charts]
    MP --> MT[Microflow Timer]

    UT --> TN_Tests[TN_Tests]
    EC --> TN_Notifications[TN_Notifications]
    CH --> TN_Dashboard[TN_Dashboard]
    MT --> TN_Notifications

    style MP fill:#0CAFFF,color:#fff
    style UT fill:#4CAF50,color:#fff
    style EC fill:#FF9800,color:#fff
    style CH fill:#607D8B,color:#fff
    style MT fill:#00BCD4,color:#fff
```

---

## Apendice F — Convencoes de Codigo

### F.1. Nomenclatura de Artefatos

| Artefato | Convencao | Exemplo | Anti-Exemplo |
|---|---|---|---|
| **Modulo** | `TN_{NomeContexto}` | `TN_Core` | `Core`, `TradeNotes_Core` |
| **Entidade** | `PascalCase` (substantivo) | `DealerSupplier` | `dealer_supplier`, `tblDealer` |
| **Atributo** | `PascalCase` | `NoteNumber`, `CreatedAt` | `note_number`, `created_at` |
| **Associacao** | `{Entidade}_{EntidadeRelacionada}` | `Note_Country` | `NoteCountryAssoc` |
| **Enumeracao** | `Enum_{Nome}` | `Enum_NoteType` | `NoteType`, `eNoteType` |
| **Microflow** | `{Prefixo}_{Contexto}_{Acao}` | `ACT_Note_Create` | `CreateNote`, `mfNoteCreate` |
| **Nanoflow** | `NFO_{Contexto}_{Acao}` | `NFO_Note_ValidateFields` | `nfValidate`, `Validate_Note` |
| **Page** | `{Contexto}_{Funcao}` | `Note_Create` | `CreateNotePage`, `pgNoteNew` |
| **Snippet** | `SNP_{Contexto}_{Conteudo}` | `SNP_Note_StatusBadge` | `StatusBadge`, `snpBadge` |
| **Document Template** | `DT_{Nome}` | `DT_DebtNote` | `DebtNoteTemplate` |
| **Workflow** | `WF_{Nome}` | `WF_NoteApproval` | `ApprovalWorkflow` |
| **Constant** | `CONST_{Nome}` | `CONST_ClosingDay` | `ClosingDay`, `cClosingDay` |
| **Rule** | `RULE_{Condicao}` | `RULE_IsWithinPeriod` | `IsWithinPeriod`, `ruleCheck` |
| **Test Microflow** | `TEST_{Modulo}_{Cenario}` | `TEST_Core_CreateNoteValid` | `TestCreateNote` |
| **Factory** | `FAC_{Contexto}` | `FAC_CreateTestNote` | `CreateTestData` |

### F.2. Prefixos de Microflow — Referencia Rapida

| Prefixo | Tipo | Trigger | Retorno Tipico |
|---|---|---|---|
| `ACT_` | Action | Botao de pagina | Void ou Object |
| `SUB_` | Sub-microflow | Chamada de outro microflow | Variavel |
| `VAL_` | Validation | Antes de acao critica | Boolean |
| `DS_` | Data Source | Widget (Data View, List) | Object ou List |
| `ACE_` | After Commit Event | After Commit de entidade | Void |
| `BCE_` | Before Commit Event | Before Commit de entidade | Void |
| `ON_` | On Change | Evento on-change de widget | Void |
| `NFO_` | Nanoflow | Client-side | Variavel |
| `TEST_` | Teste | Unit Testing Module | Boolean (true = pass) |
| `FAC_` | Factory | Microflows de teste | Object |

### F.3. Boas Praticas

- **Uma responsabilidade por microflow** — microflows extensos devem ser divididos em `SUB_` reutilizaveis
- **Validacoes separadas** — toda validacao em `VAL_` dedicado, nunca inline no `ACT_`
- **Event Handlers leves** — `BCE_` e `ACE_` devem delegar logica pesada para `SUB_`
- **Nanoflows para UX** — logica client-side (validacao visual, toggle de campos) em `NFO_`
- **Constantes para valores magicos** — nunca hardcode; usar `CONST_` configuravel por ambiente
- **XPath em Entity Access** — filtros de seguranca devem estar nas Entity Access Rules, nao nos microflows

---

## Apendice G — Checklist de Configuracao

### G.1. Ambiente Mendix Studio Pro

- [ ] Mendix Studio Pro 11 instalado e atualizado
- [ ] Projeto TradeNotes clonado do Team Server
- [ ] Modulos do Marketplace importados:
  - [ ] Unit Testing Module
  - [ ] Email Connector
  - [ ] Charts Widget
  - [ ] Microflow Timer
- [ ] App Security configurado como **Production**
- [ ] User Roles criados: Criador, Aprovador, Analista, Admin
- [ ] Demo Users configurados para cada role (ambiente de desenvolvimento)

### G.2. Estrutura de Modulos

- [ ] `TN_Commons` — Enumeracoes, Constants, Rules, Layouts, Snippets
- [ ] `TN_Identity` — UserProfile (gen. System.User), Login Page
- [ ] `TN_MasterData` — Country, Currency, DealerSupplier, PartnerCompany, BusinessLocation, Account, DOA, BankDetail, ProfitCenter, CostCenter
- [ ] `TN_Core` — Note, Attachment, StatusHistory
- [ ] `TN_Workflow` — WF_NoteApproval, User Tasks
- [ ] `TN_Documents` — DT_DebtNote, DT_CreditNote
- [ ] `TN_Notifications` — Notification, Email Templates, Polling
- [ ] `TN_Dashboard` — NPEs, Charts, Home Page
- [ ] `TN_Admin` — Overview Pages, User Management
- [ ] `TN_Tests` — Factories, Teardown, Test Microflows

### G.3. Seguranca

- [ ] App Security nivel: Production
- [ ] Module Roles configurados em cada modulo
- [ ] User Roles mapeados para Module Roles (conforme Apendice A)
- [ ] Entity Access Rules configuradas com XPath (conforme Apendice A.3)
- [ ] Page Access configurado por Module Role
- [ ] Microflow Access configurado por Module Role
- [ ] Nanoflow Access configurado (client-side security)

### G.4. Integracao e Infraestrutura

- [ ] Constantes de SMTP configuradas (`CONST_SMTPHost`, `CONST_SMTPPort`, `CONST_SystemEmailFrom`)
- [ ] Email Connector configurado e testado
- [ ] Scheduled Event `SE_CheckPendingNotifications` ativado
- [ ] `CONST_ClosingDay` definido (default: 25)
- [ ] `CONST_PaginationSize` definido (default: 20)
- [ ] `CONST_MaxFileSize` definido (default: 20MB)
- [ ] `CONST_MaxFilesPerUpload` definido (default: 10)

### G.5. Testes

- [ ] Modulo `TN_Tests` criado com estrutura de pastas
- [ ] Factories implementadas: `FAC_CreateTestMasterData`, `FAC_CreateTestUser`, `FAC_CreateTestNote`, `FAC_CreateTestDOA`
- [ ] Teardown implementado: `SUB_CleanupTestData`
- [ ] 45 Test Microflows implementados e passando
- [ ] Pagina `UnitTestOverview` adicionada ao menu (apenas Admin)
- [ ] CI/CD endpoints configurados (`/api/unittests/start`, `/api/unittests/status`)

### G.6. Deploy

- [ ] Ambiente de desenvolvimento configurado
- [ ] Ambiente de teste (acceptance) configurado
- [ ] Ambiente de producao configurado
- [ ] Constantes ajustadas por ambiente
- [ ] Backup automatico habilitado
- [ ] Monitoramento e logging configurados

---

[<< Anterior: Glossario](glossario.md) | [Voltar ao README >>](../README.md)
