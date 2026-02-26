<div align="center">

# Estrategia de Testes e Qualidade

### TradeNotes — Unit Testing, Piramide de Testes e Catalogo

[![Tests](https://img.shields.io/badge/Unit_Tests-45-green?style=flat-square)]()
[![Module](https://img.shields.io/badge/Unit_Testing-Marketplace-0CAFFF?style=flat-square)]()
[![Pattern](https://img.shields.io/badge/Pattern-AAA_(Arrange--Act--Assert)-blue?style=flat-square)]()

</div>

---

[← Voltar ao README](../README.md) | [Anterior: Modelo de Dominio](03-modelo-dominio.md) | [Proximo: Mapa de Entregaveis →](05-mapa-entregaveis.md)

---

## 1. Piramide de Testes (Mendix)

```mermaid
graph TD
    subgraph Piramide["Piramide de Testes"]
        E2E["🔺 E2E<br/>ATS / Manual"]
        INT["🔶 Integracao<br/>Cross-module microflows"]
        UNIT["🟩 Unitarios<br/>Unit Testing Module (Marketplace)"]
        RULES["🟦 Regras / Rules<br/>Validacoes de dominio"]
    end

    E2E --> INT --> UNIT --> RULES

    style E2E fill:#F44336,color:#fff
    style INT fill:#FF9800,color:#fff
    style UNIT fill:#4CAF50,color:#fff
    style RULES fill:#2196F3,color:#fff
```

| Nivel | Ferramenta | Quantidade | Responsavel |
|---|---|---|---|
| Regras/Rules | Mendix Validation Rules + Rules | ~10 | Developer |
| Unitarios | Unit Testing Module (Marketplace) | **45** | Developer |
| Integracao | Unit Testing Module (cross-module) | ~10 | Developer + QA |
| E2E | ATS (Application Test Suite) / Manual | ~50 | QA |

---

## 2. Unit Testing Module (Mendix Marketplace)

**Modulo:** [Unit Testing](https://marketplace.mendix.com/link/component/390)

### Configuracao

1. Importar o modulo `UnitTesting` do Marketplace
2. Criar o modulo `TN_Tests` dedicado a testes
3. Todos os microflows de teste comecam com prefixo `TEST_`
4. O Unit Testing Module descobre automaticamente microflows com esse prefixo
5. Configurar a pagina `UnitTestOverview` no menu de navegacao (apenas Admin)

### Organizacao do Modulo TN_Tests

```mermaid
graph TD
    TN_Tests[TN_Tests] --> Factories[_Factories]
    TN_Tests --> Teardown[_Teardown]
    TN_Tests --> Core[Core]
    TN_Tests --> Workflow[Workflow]
    TN_Tests --> MasterData[MasterData]
    TN_Tests --> Notifications[Notifications]
    TN_Tests --> Documents[Documents]
    TN_Tests --> Rules[Rules/Commons]

    Factories --> F1[FAC_CreateTestNote]
    Factories --> F2[FAC_CreateTestUser]
    Factories --> F3[FAC_CreateTestMasterData]
    Factories --> F4[FAC_CreateTestDOA]

    Teardown --> T1[SUB_CleanupTestData]

    Core --> C1["TEST_Core_CreateNote*<br/>(9 tests)"]
    Workflow --> W1["TEST_Workflow_*<br/>(14 tests)"]
    MasterData --> M1["TEST_MasterData_*<br/>(6 tests)"]
    Notifications --> N1["TEST_Notification_*<br/>(3 tests)"]
    Documents --> D1["TEST_Documents_*<br/>(3 tests)"]
    Rules --> R1["TEST_Rules_*<br/>(6 tests)"]

    style TN_Tests fill:#F44336,color:#fff
    style Core fill:#4CAF50,color:#fff
    style Workflow fill:#FF9800,color:#fff
    style MasterData fill:#2196F3,color:#fff
```

---

## 3. Padrao de Microflow de Teste (Arrange-Act-Assert)

```mermaid
graph TD
    START([Start]) --> ARRANGE

    subgraph ARRANGE["📋 ARRANGE"]
        A1[FAC_CreateTestMasterData] --> A2[FAC_CreateTestUser]
    end

    ARRANGE --> ACT

    subgraph ACT["⚡ ACT"]
        B1[Create Object: Note] --> B2[Commit Object]
    end

    ACT --> ASSERT

    subgraph ASSERT["✅ ASSERT"]
        C1[AssertNotEmpty] --> C2[AssertTrue: NoteNumber > 0]
        C2 --> C3[AssertEquals: Status = NovaSolicitacao]
    end

    ASSERT --> CLEANUP

    subgraph CLEANUP["🧹 CLEANUP"]
        D1[SUB_CleanupTestData]
    end

    CLEANUP --> END([Return true])

    style ARRANGE fill:#2196F3,color:#fff
    style ACT fill:#FF9800,color:#fff
    style ASSERT fill:#4CAF50,color:#fff
    style CLEANUP fill:#9E9E9E,color:#fff
```

---

## 4. Catalogo Completo de Testes Unitarios

### 4.1. Core (9 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-01 | `TEST_Core_CreateNoteND_Valid` | Criacao de ND com todos os campos obrigatorios |
| UT-02 | `TEST_Core_CreateNoteNC_Valid` | Criacao de NC com todos os campos obrigatorios |
| UT-03 | `TEST_Core_CreateNote_MissingRequired` | VAL rejeita nota incompleta |
| UT-04 | `TEST_Core_CreateNote_ValueZero` | Validation Rule rejeita Value = 0 |
| UT-05 | `TEST_Core_CreateNote_ValueNegative` | Validation Rule rejeita Value < 0 |
| UT-06 | `TEST_Core_CreateNote_OutOfPeriod` | RULE_IsWithinPeriod → ForaPeriodo |
| UT-07 | `TEST_Core_CreateNote_WithinPeriod` | RULE_IsWithinPeriod → NovaSolicitacao |
| UT-08 | `TEST_Core_EditNote_AllowedStatus` | Edicao permitida em status editaveis |
| UT-09 | `TEST_Core_EditNote_ForbiddenStatus` | Edicao bloqueada em status nao editaveis |

### 4.2. Workflow (14 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-14 | `TEST_Workflow_SubmitForApproval_Valid` | NovaSolicitacao → WorkflowAprovador |
| UT-15 | `TEST_Workflow_SubmitForApproval_MissingFields` | Submissao bloqueada |
| UT-16 | `TEST_Workflow_Approve_ValidTransition` | WorkflowAprovador → AnaliseForeign |
| UT-17 | `TEST_Workflow_Reject_WithReason` | WorkflowAprovador → Reprovado com motivo |
| UT-18 | `TEST_Workflow_Reject_WithoutReason` | Reprovacao bloqueada sem motivo |
| UT-19 | `TEST_Workflow_AnalystApproveRegistration` | AnaliseForeign → AprovadoRegistro |
| UT-20 | `TEST_Workflow_AnalystSendTradeFinance` | AnaliseForeign → EnviadoTradeFinance |
| UT-21 | `TEST_Workflow_AnalystPendencyAccounting` | AnaliseForeign → PendenciaContabil |
| UT-22 | `TEST_Workflow_RegisterSAP` | AprovadoRegistro → RegistradoSAP |
| UT-23 | `TEST_Workflow_RegisterSAP_WithDocNumber` | Registro com SAPDocumentNumber |
| UT-24 | `TEST_Workflow_RescueOutOfPeriod` | ForaPeriodo → AnaliseForeign |
| UT-25 | `TEST_Workflow_InvalidTransition_NovaToSAP` | Transicao invalida rejeitada |
| UT-26 | `TEST_Workflow_InvalidTransition_SAPToAny` | Estado final nao permite transicao |
| UT-27 | `TEST_Workflow_Resubmit_AfterReject` | Reprovado → WorkflowAprovador |

### 4.3. MasterData (6 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-28 | `TEST_MasterData_DOAResolve_ValidApprover` | Retorna aprovador correto |
| UT-29 | `TEST_MasterData_DOAResolve_ValueAboveRange` | Sem aprovador acima da faixa |
| UT-30 | `TEST_MasterData_DOAResolve_NoLocation` | Sem aprovador para local sem DOA |
| UT-31 | `TEST_MasterData_IntercompanyAutoFill` | Intercompany preenche contas |
| UT-32 | `TEST_MasterData_NonIntercompanyNoFill` | Nao-intercompany nao preenche |
| UT-33 | `TEST_MasterData_DealerSearch_CaseInsensitive` | Busca case-insensitive |

### 4.4. Notifications (3 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-34 | `TEST_Notification_CreatedOnStatusChange` | Notificacao criada ao mudar status |
| UT-35 | `TEST_Notification_MarkAsRead` | Marcar como lida |
| UT-36 | `TEST_Notification_CountUnread` | Contagem correta |

### 4.5. Documents (3 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-37 | `TEST_Documents_GeneratePDF_ND` | PDF gerado para ND |
| UT-38 | `TEST_Documents_GeneratePDF_NC` | PDF gerado com titulo "CREDIT NOTE" |
| UT-39 | `TEST_Documents_GeneratePDF_MinimalFields` | PDF com campos minimos |

### 4.6. Rules/Commons (6 testes)

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-40 | `TEST_Rules_IsWithinPeriod_Day1` | Dia 1 → true |
| UT-41 | `TEST_Rules_IsWithinPeriod_Day25` | Dia 25 → true (borda) |
| UT-42 | `TEST_Rules_IsWithinPeriod_Day26` | Dia 26 → false (borda) |
| UT-43 | `TEST_Rules_IsWithinPeriod_Day31` | Dia 31 → false |
| UT-44 | `TEST_Rules_CanEditNote` | Valida status editaveis |
| UT-45 | `TEST_Rules_CanSubmitNote` | Valida status submissiveis |

---

## 5. Factories de Dados de Teste

| Factory Microflow | Parametros | Retorno | Descricao |
|---|---|---|---|
| `FAC_CreateTestMasterData` | — | NPE com referencias | Cria Country, Currency, BusinessLocation, DealerSupplier, Accounts |
| `FAC_CreateTestUser` | `Enum_Role` | `UserProfile` | Cria UserProfile com role especificado |
| `FAC_CreateTestNote` | `Enum_NoteType`, `Enum_NoteStatus` | `Note` | Cria Note completa com todas as associacoes |
| `FAC_CreateTestDOA` | `UserProfile`, `BusinessLocation`, `min`, `max` | `DOA` | Cria registro DOA vinculado |

---

## 6. CI/CD Integration

```mermaid
graph LR
    A[Build] --> B[Deploy<br/>Test Env]
    B --> C[Run Unit Tests<br/>REST API]
    C --> D{All Pass?}
    D -->|Sim| E[Deploy<br/>Acceptance]
    D -->|Nao| F[Notificar<br/>Equipe]

    style A fill:#2196F3,color:#fff
    style C fill:#4CAF50,color:#fff
    style E fill:#28a745,color:#fff
    style F fill:#F44336,color:#fff
```

**Endpoints do Unit Testing Module:**

```
POST /api/unittests/start
GET  /api/unittests/status
```

---

## 7. Definition of Done (DoD) — Mendix

Para que um Item de Backlog seja **DONE**:

- [ ] Domain Model — Entidades, atributos e associacoes criados
- [ ] Microflows — Todos os microflows listados implementados
- [ ] Nanoflows — Logica client-side implementada
- [ ] Pages — Paginas criadas com widgets especificados, responsivas
- [ ] Security — Entity Access, Page Access e Microflow Access configurados
- [ ] Testes Unitarios — Todos os `TEST_` microflows passando
- [ ] Criterios de Aceitacao — Verificados manualmente ou via teste
- [ ] Code Review — Revisao por pelo menos 1 membro no Team Server
- [ ] Sem Erros — Nenhum erro ou warning critico no Mendix Studio Pro
- [ ] Deploy — Funcionalidade deployada no ambiente de teste

---

[← Voltar ao README](../README.md) | [Anterior: Modelo de Dominio](03-modelo-dominio.md) | [Proximo: Mapa de Entregaveis →](05-mapa-entregaveis.md)
