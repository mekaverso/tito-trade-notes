<div align="center">

# Entregavel 4 — Workflow de Aprovacao

### TradeNotes — Submissao, Aprovacao, Acoes do Analista e Fechamento Mensal

[![Modulo](https://img.shields.io/badge/Modulo-TN__Workflow-FF9800?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S3--S4-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-4-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-29-orange?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-17-purple?style=flat-square)]()

</div>

---

[← Anterior: E3 — Gestao de Notas](E3-gestao-notas.md) | [Proximo: E5 — Geracao de PDF →](E5-geracao-pdf.md)

---

## Visao Geral

O Entregavel 4 implementa o **motor de workflow** do TradeNotes: o fluxo completo desde a submissao de uma nota pelo Criador, passando pela aprovacao via Mendix Workflow, ate as acoes do Analista (Foreign Operations) e o controle de fechamento mensal. O modulo **TN_Workflow** orquestra todas as transicoes da maquina de estados `Enum_NoteStatus`.

```mermaid
graph LR
    E3["E3<br/>Gestao de Notas"] --> E4["E4<br/>Workflow de Aprovacao"]
    E4 --> E5["E5<br/>PDF"]
    E4 --> E6["E6<br/>Notificacoes"]

    style E3 fill:#F44336,color:#fff
    style E4 fill:#FF9800,color:#fff
    style E5 fill:#9C27B0,color:#fff
    style E6 fill:#00BCD4,color:#fff
```

### Maquina de Estados Completa

```mermaid
stateDiagram-v2
    [*] --> NovaSolicitacao : Criar Nota
    NovaSolicitacao --> WorkflowAprovador : Submeter (Criador)
    NovaSolicitacao --> ForaPeriodo : Dia > CONST_ClosingDay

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

---

## Indice de Items

| # | Item | Energy | BI | Artefato Principal |
|---|---|---|---|---|
| 4.1 | [Submeter para Aprovacao](#item-41--submeter-para-aprovacao) | 5 | 9 | `ACT_Note_SubmitForApproval` |
| 4.2 | [Aprovar / Reprovar](#item-42--aprovar--reprovar) | 8 | 10 | `WF_NoteApproval` |
| 4.3 | [Acoes do Analista](#item-43--acoes-do-analista) | 13 | 10 | 8 Microflows de transicao |
| 4.4 | [Fechamento Mensal](#item-44--fechamento-mensal) | 3 | 8 | `RULE_IsWithinPeriod` |
| **Total** | | **29** | | |

---

## Item 4.1 — Submeter para Aprovacao

[![Energy](https://img.shields.io/badge/Energy-5-orange?style=flat-square)]()
[![BI](https://img.shields.io/badge/BI-9-blue?style=flat-square)]()

### Descricao

O Criador submete uma nota para aprovacao. O sistema executa uma cadeia de validacao completa antes de alterar o status e disparar o Mendix Workflow. O aprovador e resolvido automaticamente via DOA (Delegation of Authority).

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Microflow** | `ACT_Note_SubmitForApproval` | Orquestra a submissao: valida, resolve aprovador, inicia workflow |
| **Microflow** | `VAL_Note_RequiredFields` | Valida campos obrigatorios (retorna Boolean + Validation Feedback) |
| **Microflow** | `VAL_Note_ValidateTransition` | Valida se a transicao de status e permitida pela maquina de estados |
| **Microflow** | `SUB_DOA_ResolveApprover` | Busca aprovador via DOA (BusinessLocation + faixa de valor) |
| **Rule** | `RULE_CanSubmitNote` | `$Status = NovaSolicitacao OR $Status = Reprovado` |

### Fluxo de Submissao

```mermaid
flowchart TD
    START([Criador clica<br/>'Submeter']) --> VALIDATE_STATUS

    VALIDATE_STATUS{"RULE_CanSubmitNote?<br/>Status = NovaSolicitacao<br/>ou Reprovado"}
    VALIDATE_STATUS -->|Nao| ERROR_STATUS["Validation Feedback:<br/>'Nota nao pode ser<br/>submetida neste status'"]
    VALIDATE_STATUS -->|Sim| VALIDATE_FIELDS

    VALIDATE_FIELDS{"VAL_Note_RequiredFields?<br/>Todos campos<br/>obrigatorios preenchidos"}
    VALIDATE_FIELDS -->|Nao| ERROR_FIELDS["Validation Feedback:<br/>Lista de campos<br/>faltantes"]
    VALIDATE_FIELDS -->|Sim| VALIDATE_TRANSITION

    VALIDATE_TRANSITION{"VAL_Note_ValidateTransition?<br/>NovaSolicitacao →<br/>WorkflowAprovador"}
    VALIDATE_TRANSITION -->|Invalida| ERROR_TRANSITION["Validation Feedback:<br/>'Transicao de status<br/>nao permitida'"]
    VALIDATE_TRANSITION -->|Valida| RESOLVE_DOA

    RESOLVE_DOA["SUB_DOA_ResolveApprover<br/>(BusinessLocation + Value)"]
    RESOLVE_DOA --> CHECK_APPROVER

    CHECK_APPROVER{"Aprovador<br/>encontrado?"}
    CHECK_APPROVER -->|Nao| ERROR_DOA["Validation Feedback:<br/>'Nenhum aprovador encontrado<br/>para esta faixa de valor'"]
    CHECK_APPROVER -->|Sim| UPDATE_STATUS

    UPDATE_STATUS["Change Object:<br/>Status = WorkflowAprovador<br/>Note_Approver = Aprovador"]
    UPDATE_STATUS --> COMMIT["Commit Note"]
    COMMIT --> START_WF["Call Workflow:<br/>WF_NoteApproval"]
    START_WF --> SUCCESS(["Nota submetida<br/>com sucesso"])

    ERROR_STATUS --> END_ERROR([Retorna ao formulario])
    ERROR_FIELDS --> END_ERROR
    ERROR_TRANSITION --> END_ERROR
    ERROR_DOA --> END_ERROR

    style START fill:#4CAF50,color:#fff
    style SUCCESS fill:#4CAF50,color:#fff
    style ERROR_STATUS fill:#F44336,color:#fff
    style ERROR_FIELDS fill:#F44336,color:#fff
    style ERROR_TRANSITION fill:#F44336,color:#fff
    style ERROR_DOA fill:#F44336,color:#fff
    style RESOLVE_DOA fill:#2196F3,color:#fff
    style UPDATE_STATUS fill:#FF9800,color:#fff
    style START_WF fill:#9C27B0,color:#fff
```

### Atividades

1. Implementar `ACT_Note_SubmitForApproval` com cadeia de validacao completa
2. Implementar `VAL_Note_ValidateTransition` — verifica pares (FromStatus, ToStatus) permitidos
3. Integrar chamada a `SUB_DOA_ResolveApprover` do modulo TN_MasterData
4. Configurar mudanca de Status para `WorkflowAprovador` e associacao `Note_Approver`
5. Integrar chamada ao Workflow `WF_NoteApproval` apos commit
6. Configurar Microflow Access: apenas Creator e Admin podem executar

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Submissao so e permitida em status NovaSolicitacao ou Reprovado |
| CA-02 | Todos os campos obrigatorios sao validados antes da submissao |
| CA-03 | Aprovador e resolvido automaticamente via DOA (BusinessLocation + faixa de valor) |
| CA-04 | Se nao houver aprovador na DOA, a submissao e bloqueada com mensagem clara |
| CA-05 | Apos submissao, Status muda para WorkflowAprovador |
| CA-06 | Workflow WF_NoteApproval e iniciado automaticamente |
| CA-07 | Analista NAO pode submeter notas (Microflow Access negado) |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-14 | `TEST_Workflow_SubmitForApproval_Valid` | NovaSolicitacao → WorkflowAprovador com aprovador resolvido |
| UT-15 | `TEST_Workflow_SubmitForApproval_MissingFields` | Submissao bloqueada por campos obrigatorios faltantes |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Submissao valida | Nota completa em NovaSolicitacao, DOA configurado | Clicar "Submeter" | Status = WorkflowAprovador, aprovador associado |
| CT-02 | Submissao sem campos obrigatorios | Nota incompleta (sem Motivation) | Clicar "Submeter" | Validation Feedback: campo Motivation obrigatorio |
| CT-03 | Submissao sem DOA | Nota completa, mas sem DOA para BusinessLocation/Value | Clicar "Submeter" | Erro: "Nenhum aprovador encontrado" |
| CT-04 | Resubmissao apos reprovacao | Nota em Status=Reprovado, campos corrigidos | Clicar "Submeter" | Status = WorkflowAprovador novamente |
| CT-05 | Submissao em status invalido | Nota em AnaliseForeign | Tentar submeter | Erro: transicao nao permitida |

---

## Item 4.2 — Aprovar / Reprovar

[![Energy](https://img.shields.io/badge/Energy-8-orange?style=flat-square)]()
[![BI](https://img.shields.io/badge/BI-10-blue?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-3-purple?style=flat-square)]()

### Descricao

Mendix Workflow com User Task para aprovacao/reprovacao da nota. O Aprovador recebe a tarefa no inbox, analisa a nota e decide: aprovar (encaminha para Analise Foreign) ou reprovar (exige motivo e devolve ao Criador).

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Workflow** | `WF_NoteApproval` | Workflow Mendix com User Task de aprovacao |
| **User Task** | `UT_ApproveNote` | Tarefa atribuida ao Aprovador (2 outcomes) |
| **NPE** | `NPE_RejectionReason` | Entidade nao-persistavel para captura de motivo de reprovacao |
| **Page** | `UT_ApproveNote_TaskPage` | Pagina do User Task com dados da nota + botoes |
| **Microflow** | `ACT_Note_Approve` | Outcome "Aprovar": Status → AnaliseForeign |
| **Microflow** | `ACT_Note_Reject` | Outcome "Reprovar": valida motivo, Status → Reprovado |

### Diagrama do Workflow

```mermaid
flowchart TD
    START([Workflow Iniciado<br/>WF_NoteApproval]) --> UT

    UT["User Task:<br/>UT_ApproveNote<br/><br/>Atribuido a: Note_Approver<br/>(resolvido via DOA)"]

    UT -->|Outcome: Aprovar| APPROVE
    UT -->|Outcome: Reprovar| REJECT_MODAL

    APPROVE["ACT_Note_Approve<br/><br/>Change Object:<br/>Status = AnaliseForeign"]
    APPROVE --> COMMIT_A["Commit Note"]
    COMMIT_A --> NOTIFY_A["ACE_Note_HandleStatusChange<br/>(Notificacao ao Analista)"]
    NOTIFY_A --> END_A(["Workflow Concluido<br/>Nota em AnaliseForeign"])

    REJECT_MODAL["Abrir Modal:<br/>NPE_RejectionReason<br/><br/>Campo: Motivo (obrigatorio)"]
    REJECT_MODAL --> CHECK_REASON{"Motivo<br/>preenchido?"}
    CHECK_REASON -->|Nao| ERROR_REASON["Validation Feedback:<br/>'Motivo da reprovacao<br/>e obrigatorio'"]
    ERROR_REASON --> REJECT_MODAL
    CHECK_REASON -->|Sim| REJECT

    REJECT["ACT_Note_Reject<br/><br/>Change Object:<br/>Status = Reprovado"]
    REJECT --> CREATE_HISTORY["Create StatusHistory<br/>Reason = Motivo"]
    CREATE_HISTORY --> COMMIT_R["Commit Note"]
    COMMIT_R --> NOTIFY_R["ACE_Note_HandleStatusChange<br/>(Notificacao ao Criador)"]
    NOTIFY_R --> END_R(["Workflow Concluido<br/>Nota Reprovada"])

    style START fill:#FF9800,color:#fff
    style UT fill:#2196F3,color:#fff
    style APPROVE fill:#4CAF50,color:#fff
    style REJECT fill:#F44336,color:#fff
    style REJECT_MODAL fill:#9C27B0,color:#fff
    style END_A fill:#4CAF50,color:#fff
    style END_R fill:#F44336,color:#fff
```

### NPE_RejectionReason

| Atributo | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| `Reason` | String (unlimited) | Sim | Motivo da reprovacao |
| `RejectionDate` | DateTime | Sim (auto) | Data/hora da reprovacao |

### Atividades

1. Criar Workflow `WF_NoteApproval` no Mendix Studio Pro
2. Configurar User Task `UT_ApproveNote` com atribuicao a `Note_Approver`
3. Definir 2 outcomes: "Aprovar" e "Reprovar"
4. Criar pagina `UT_ApproveNote_TaskPage` com resumo da nota + botoes de acao
5. Criar NPE `NPE_RejectionReason` com campo Reason obrigatorio
6. Implementar `ACT_Note_Approve` — muda Status para AnaliseForeign
7. Implementar `ACT_Note_Reject` — valida motivo, muda Status para Reprovado, cria StatusHistory
8. Configurar Microflow Access: apenas Approver e Admin
9. Integrar com `ACE_Note_HandleStatusChange` para notificacoes automaticas

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-08 | Aprovador ve User Task no inbox do Mendix Workflow |
| CA-09 | Ao aprovar, Status muda de WorkflowAprovador para AnaliseForeign |
| CA-10 | Ao reprovar, modal exige preenchimento do motivo |
| CA-11 | Reprovacao sem motivo e bloqueada com Validation Feedback |
| CA-12 | Apos reprovacao, Status = Reprovado e StatusHistory criado com motivo |
| CA-13 | Notificacao enviada ao Criador apos reprovacao |
| CA-14 | Notificacao enviada ao Analista apos aprovacao |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-16 | `TEST_Workflow_Approve_ValidTransition` | WorkflowAprovador → AnaliseForeign com sucesso |
| UT-17 | `TEST_Workflow_Reject_WithReason` | WorkflowAprovador → Reprovado com motivo registrado em StatusHistory |
| UT-18 | `TEST_Workflow_Reject_WithoutReason` | Reprovacao bloqueada quando motivo esta vazio |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-06 | Aprovar nota | Nota em WorkflowAprovador, logado como Aprovador | Clicar "Aprovar" no User Task | Status = AnaliseForeign, notificacao ao Analista |
| CT-07 | Reprovar nota com motivo | Nota em WorkflowAprovador | Clicar "Reprovar", preencher motivo | Status = Reprovado, StatusHistory com motivo |
| CT-08 | Reprovar sem motivo | Nota em WorkflowAprovador | Clicar "Reprovar", deixar motivo vazio | Validation Feedback: motivo obrigatorio |
| CT-09 | Verificar inbox do Aprovador | Nota submetida | Logar como Aprovador | User Task visivel no inbox |

---

## Item 4.3 — Acoes do Analista

[![Energy](https://img.shields.io/badge/Energy-13-orange?style=flat-square)]()
[![BI](https://img.shields.io/badge/BI-10-blue?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-8-purple?style=flat-square)]()

### Descricao

O Analista (Foreign Operations) possui 8 acoes distintas de transicao de status, cada uma representada por um microflow dedicado. As acoes disponiveis variam conforme o status atual da nota, implementando a maquina de estados completa.

### Artefatos Mendix

| Tipo | Nome | Transicao | Descricao |
|---|---|---|---|
| **Microflow** | `ACT_Note_ApproveRegistration` | AnaliseForeign → AprovadoRegistro | Aprova para registro no SAP |
| **Microflow** | `ACT_Note_RejectAnalyst` | AnaliseForeign → Reprovado | Reprovar com motivo (usa NPE_RejectionReason) |
| **Microflow** | `ACT_Note_SendTradeFinance` | AnaliseForeign → EnviadoTradeFinance | Envia ao Trade Finance para analise |
| **Microflow** | `ACT_Note_PendencyAccounting` | AnaliseForeign → PendenciaContabil | Marca pendencia contabil |
| **Microflow** | `ACT_Note_RegisterSAP` | AprovadoRegistro → RegistradoSAP | Registra no SAP (preenche SAPDocumentNumber) |
| **Microflow** | `ACT_Note_ReturnFromTF` | EnviadoTradeFinance → AnaliseForeign | Retorna do Trade Finance |
| **Microflow** | `ACT_Note_ReturnFromPendency` | PendenciaContabil → AnaliseForeign | Retorna da pendencia contabil |
| **Microflow** | `ACT_Note_RescueOutOfPeriod` | ForaPeriodo → AnaliseForeign | Resgata nota fora do periodo |

### Mapa de Status e Acoes Disponiveis

```mermaid
graph TD
    subgraph "AnaliseForeign"
        AF_ACTIONS["Acoes Disponiveis"]
        AF_ACTIONS --> AF1["Aprovar Registro<br/>→ AprovadoRegistro"]
        AF_ACTIONS --> AF2["Reprovar<br/>→ Reprovado"]
        AF_ACTIONS --> AF3["Enviar Trade Finance<br/>→ EnviadoTradeFinance"]
        AF_ACTIONS --> AF4["Pendencia Contabil<br/>→ PendenciaContabil"]
    end

    subgraph "AprovadoRegistro"
        AR_ACTIONS["Acoes Disponiveis"]
        AR_ACTIONS --> AR1["Registrar SAP<br/>→ RegistradoSAP"]
    end

    subgraph "EnviadoTradeFinance"
        ETF_ACTIONS["Acoes Disponiveis"]
        ETF_ACTIONS --> ETF1["Retornar<br/>→ AnaliseForeign"]
        ETF_ACTIONS --> ETF2["Aprovar<br/>→ AprovadoRegistro"]
    end

    subgraph "PendenciaContabil"
        PC_ACTIONS["Acoes Disponiveis"]
        PC_ACTIONS --> PC1["Retornar<br/>→ AnaliseForeign"]
        PC_ACTIONS --> PC2["Aprovar<br/>→ AprovadoRegistro"]
    end

    subgraph "ForaPeriodo"
        FP_ACTIONS["Acoes Disponiveis"]
        FP_ACTIONS --> FP1["Resgatar<br/>→ AnaliseForeign"]
    end

    style AF_ACTIONS fill:#9C27B0,color:#fff
    style AR_ACTIONS fill:#8BC34A,color:#fff
    style ETF_ACTIONS fill:#1a365d,color:#fff
    style PC_ACTIONS fill:#FFC107,color:#333
    style FP_ACTIONS fill:#9E9E9E,color:#fff
```

### Mapa de Botoes por Status (SNP_Note_ActionButtons)

| Status Atual | Botao | Microflow | Conditional Visibility |
|---|---|---|---|
| AnaliseForeign | Aprovar Registro | `ACT_Note_ApproveRegistration` | Status = AnaliseForeign AND Role = Analyst |
| AnaliseForeign | Reprovar | `ACT_Note_RejectAnalyst` | Status = AnaliseForeign AND Role = Analyst |
| AnaliseForeign | Enviar Trade Finance | `ACT_Note_SendTradeFinance` | Status = AnaliseForeign AND Role = Analyst |
| AnaliseForeign | Pendencia Contabil | `ACT_Note_PendencyAccounting` | Status = AnaliseForeign AND Role = Analyst |
| AprovadoRegistro | Registrar SAP | `ACT_Note_RegisterSAP` | Status = AprovadoRegistro AND Role = Analyst |
| EnviadoTradeFinance | Retornar | `ACT_Note_ReturnFromTF` | Status = EnviadoTradeFinance AND Role = Analyst |
| EnviadoTradeFinance | Aprovar Registro | `ACT_Note_ApproveRegistration` | Status = EnviadoTradeFinance AND Role = Analyst |
| PendenciaContabil | Retornar | `ACT_Note_ReturnFromPendency` | Status = PendenciaContabil AND Role = Analyst |
| PendenciaContabil | Aprovar Registro | `ACT_Note_ApproveRegistration` | Status = PendenciaContabil AND Role = Analyst |
| ForaPeriodo | Resgatar | `ACT_Note_RescueOutOfPeriod` | Status = ForaPeriodo AND Role = Analyst |

### Atividades

1. Implementar `ACT_Note_ApproveRegistration` — valida transicao, muda Status para AprovadoRegistro
2. Implementar `ACT_Note_RejectAnalyst` — abre modal NPE_RejectionReason, valida motivo, muda Status para Reprovado
3. Implementar `ACT_Note_SendTradeFinance` — muda Status para EnviadoTradeFinance
4. Implementar `ACT_Note_PendencyAccounting` — muda Status para PendenciaContabil
5. Implementar `ACT_Note_RegisterSAP` — solicita SAPDocumentNumber, define RegistrationDate, muda Status para RegistradoSAP
6. Implementar `ACT_Note_ReturnFromTF` — muda Status de volta para AnaliseForeign
7. Implementar `ACT_Note_ReturnFromPendency` — muda Status de volta para AnaliseForeign
8. Implementar `ACT_Note_RescueOutOfPeriod` — muda Status de ForaPeriodo para AnaliseForeign
9. Todos os microflows devem chamar `VAL_Note_ValidateTransition` antes de executar a mudanca
10. Configurar Microflow Access: apenas Analyst e Admin
11. Atualizar `SNP_Note_ActionButtons` no modulo TN_Core com Conditional Visibility para cada botao

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-15 | Analista ve apenas os botoes de acao validos para o status atual |
| CA-16 | Cada transicao e validada por VAL_Note_ValidateTransition antes da execucao |
| CA-17 | Reprovacao pelo Analista exige motivo (mesma NPE do Aprovador) |
| CA-18 | Registro SAP exige preenchimento de SAPDocumentNumber |
| CA-19 | Apos registro SAP, RegistrationDate e definida automaticamente |
| CA-20 | Status RegistradoSAP e estado final — nenhuma acao disponivel |
| CA-21 | StatusHistory e criado para cada transicao (via ACE_Note_HandleStatusChange) |
| CA-22 | Notificacoes disparadas automaticamente a cada mudanca de status |
| CA-23 | Criador NAO consegue executar acoes de Analista (Microflow Access) |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-19 | `TEST_Workflow_AnalystApproveRegistration` | AnaliseForeign → AprovadoRegistro |
| UT-20 | `TEST_Workflow_AnalystSendTradeFinance` | AnaliseForeign → EnviadoTradeFinance |
| UT-21 | `TEST_Workflow_AnalystPendencyAccounting` | AnaliseForeign → PendenciaContabil |
| UT-22 | `TEST_Workflow_RegisterSAP` | AprovadoRegistro → RegistradoSAP |
| UT-23 | `TEST_Workflow_RegisterSAP_WithDocNumber` | Registro SAP com SAPDocumentNumber preenchido |
| UT-24 | `TEST_Workflow_RescueOutOfPeriod` | ForaPeriodo → AnaliseForeign |
| UT-25 | `TEST_Workflow_InvalidTransition_NovaToSAP` | Transicao invalida NovaSolicitacao → RegistradoSAP rejeitada |
| UT-26 | `TEST_Workflow_InvalidTransition_SAPToAny` | Estado final RegistradoSAP nao permite nenhuma transicao |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-10 | Aprovar para registro | Nota em AnaliseForeign | Clicar "Aprovar Registro" | Status = AprovadoRegistro |
| CT-11 | Enviar para Trade Finance | Nota em AnaliseForeign | Clicar "Enviar Trade Finance" | Status = EnviadoTradeFinance |
| CT-12 | Pendencia contabil | Nota em AnaliseForeign | Clicar "Pendencia Contabil" | Status = PendenciaContabil |
| CT-13 | Reprovar como Analista | Nota em AnaliseForeign | Clicar "Reprovar", preencher motivo | Status = Reprovado, StatusHistory com motivo |
| CT-14 | Registrar no SAP | Nota em AprovadoRegistro | Preencher SAPDocumentNumber e clicar "Registrar" | Status = RegistradoSAP, RegistrationDate preenchida |
| CT-15 | Registrar sem SAPDocumentNumber | Nota em AprovadoRegistro | Clicar "Registrar" sem preencher numero | Validation Feedback: numero obrigatorio |
| CT-16 | Retornar do Trade Finance | Nota em EnviadoTradeFinance | Clicar "Retornar" | Status = AnaliseForeign |
| CT-17 | Retornar de Pendencia Contabil | Nota em PendenciaContabil | Clicar "Retornar" | Status = AnaliseForeign |
| CT-18 | Resgatar nota fora do periodo | Nota em ForaPeriodo | Clicar "Resgatar" como Analista | Status = AnaliseForeign |
| CT-19 | Tentar acao em estado final | Nota em RegistradoSAP | Verificar botoes de acao | Nenhum botao de acao disponivel |
| CT-20 | Criador tenta acao de Analista | Nota em AnaliseForeign, logado como Criador | Tentar executar microflow | Microflow Access negado |

---

## Item 4.4 — Fechamento Mensal

[![Energy](https://img.shields.io/badge/Energy-3-orange?style=flat-square)]()
[![BI](https://img.shields.io/badge/BI-8-blue?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-6-purple?style=flat-square)]()

### Descricao

Controle de fechamento mensal baseado no dia definido em `CONST_ClosingDay` (default: dia 25). Notas criadas apos o dia de fechamento recebem automaticamente o status `ForaPeriodo`. O Analista pode resgatar essas notas quando o proximo periodo abrir.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Rule** | `RULE_IsWithinPeriod` | `parseInteger(formatDateTime($Date, 'dd')) <= $CONST_ClosingDay` |
| **Constant** | `CONST_ClosingDay` | Integer, default = 25 |
| **Microflow** | `BCE_Note_SetTimestamps` | Before Commit Event: verifica periodo e ajusta Status se necessario |
| **Microflow** | `ACT_Note_RescueOutOfPeriod` | Analista resgata nota ForaPeriodo → AnaliseForeign |

### Logica de Fechamento

```mermaid
flowchart TD
    START([Before Commit:<br/>BCE_Note_SetTimestamps]) --> IS_NEW{"Objeto novo?<br/>($Note/NoteNumber = empty)"}

    IS_NEW -->|Sim| SET_CREATED["CreatedAt = [%CurrentDateTime%]"]
    IS_NEW -->|Nao| SET_UPDATED

    SET_CREATED --> CHECK_PERIOD
    CHECK_PERIOD{"RULE_IsWithinPeriod?<br/>Dia atual <= CONST_ClosingDay"}

    CHECK_PERIOD -->|Sim| STATUS_NORMAL["Status = NovaSolicitacao<br/>(dentro do periodo)"]
    CHECK_PERIOD -->|Nao| STATUS_FORA["Status = ForaPeriodo<br/>(fora do periodo)"]

    STATUS_NORMAL --> SET_UPDATED
    STATUS_FORA --> SET_UPDATED

    SET_UPDATED["UpdatedAt = [%CurrentDateTime%]"]
    SET_UPDATED --> END_COMMIT(["Continua Commit"])

    style START fill:#2196F3,color:#fff
    style CHECK_PERIOD fill:#FF9800,color:#fff
    style STATUS_NORMAL fill:#4CAF50,color:#fff
    style STATUS_FORA fill:#9E9E9E,color:#fff
    style END_COMMIT fill:#607D8B,color:#fff
```

### Atividades

1. Implementar `RULE_IsWithinPeriod` como Mendix Rule (retorna Boolean)
2. Configurar constante `CONST_ClosingDay` com valor default 25
3. Integrar verificacao de periodo no `BCE_Note_SetTimestamps` para notas novas
4. Garantir que notas criadas apos dia 25 recebam Status = ForaPeriodo automaticamente
5. Integrar `ACT_Note_RescueOutOfPeriod` no mapa de botoes do Analista

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-24 | Nota criada no dia 1 recebe Status = NovaSolicitacao |
| CA-25 | Nota criada no dia 25 recebe Status = NovaSolicitacao (borda inclusiva) |
| CA-26 | Nota criada no dia 26 recebe Status = ForaPeriodo |
| CA-27 | Nota criada no dia 31 recebe Status = ForaPeriodo |
| CA-28 | CONST_ClosingDay e configuravel pelo Admin |
| CA-29 | Analista pode resgatar nota ForaPeriodo via ACT_Note_RescueOutOfPeriod |
| CA-30 | Criador NAO pode resgatar nota ForaPeriodo (Microflow Access) |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-40 | `TEST_Rules_IsWithinPeriod_Day1` | Dia 1 → true (dentro do periodo) |
| UT-41 | `TEST_Rules_IsWithinPeriod_Day25` | Dia 25 → true (borda inclusiva) |
| UT-42 | `TEST_Rules_IsWithinPeriod_Day26` | Dia 26 → false (fora do periodo) |
| UT-43 | `TEST_Rules_IsWithinPeriod_Day31` | Dia 31 → false |
| UT-44 | `TEST_Rules_CanEditNote` | Valida quais status permitem edicao |
| UT-45 | `TEST_Rules_CanSubmitNote` | Valida quais status permitem submissao |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-21 | Criar nota dia 15 | Data do sistema = dia 15 | Criar nova nota | Status = NovaSolicitacao |
| CT-22 | Criar nota dia 25 (borda) | Data do sistema = dia 25 | Criar nova nota | Status = NovaSolicitacao |
| CT-23 | Criar nota dia 26 | Data do sistema = dia 26 | Criar nova nota | Status = ForaPeriodo |
| CT-24 | Criar nota dia 31 | Data do sistema = dia 31 | Criar nova nota | Status = ForaPeriodo |
| CT-25 | Resgatar nota fora do periodo | Nota em ForaPeriodo, logado como Analista | Clicar "Resgatar" | Status = AnaliseForeign |
| CT-26 | Criador tenta resgatar | Nota em ForaPeriodo, logado como Criador | Tentar executar resgate | Microflow Access negado |

---

## Resumo de Artefatos — E4

```mermaid
pie title Distribuicao de Energy por Item
    "4.1 Submeter (5)" : 5
    "4.2 Aprovar/Reprovar (8)" : 8
    "4.3 Acoes Analista (13)" : 13
    "4.4 Fechamento Mensal (3)" : 3
```

| Tipo | Quantidade | Artefatos |
|---|---|---|
| Workflow | 1 | `WF_NoteApproval` |
| User Task | 1 | `UT_ApproveNote` (outcomes: Aprovar, Reprovar) |
| Pages | 1 | `UT_ApproveNote_TaskPage` |
| Microflows | 12 | `ACT_Note_SubmitForApproval`, `VAL_Note_RequiredFields`, `VAL_Note_ValidateTransition`, `ACT_Note_Approve`, `ACT_Note_Reject`, `ACT_Note_ApproveRegistration`, `ACT_Note_RejectAnalyst`, `ACT_Note_SendTradeFinance`, `ACT_Note_PendencyAccounting`, `ACT_Note_RegisterSAP`, `ACT_Note_ReturnFromTF`, `ACT_Note_ReturnFromPendency`, `ACT_Note_RescueOutOfPeriod` |
| NPE | 1 | `NPE_RejectionReason` |
| Rules | 1 | `RULE_IsWithinPeriod` |
| Constants | 1 | `CONST_ClosingDay` |
| Unit Tests | 17 | UT-14 a UT-27 (Workflow) + UT-40 a UT-45 (Rules) |
| Casos de Teste | 26 | CT-01 a CT-26 |

### Cobertura de Transicoes

```mermaid
graph LR
    subgraph "Transicoes Cobertas por Testes"
        T1["NovaSolicitacao → WorkflowAprovador<br/>UT-14"]
        T2["WorkflowAprovador → AnaliseForeign<br/>UT-16"]
        T3["WorkflowAprovador → Reprovado<br/>UT-17, UT-18"]
        T4["AnaliseForeign → AprovadoRegistro<br/>UT-19"]
        T5["AnaliseForeign → EnviadoTradeFinance<br/>UT-20"]
        T6["AnaliseForeign → PendenciaContabil<br/>UT-21"]
        T7["AprovadoRegistro → RegistradoSAP<br/>UT-22, UT-23"]
        T8["ForaPeriodo → AnaliseForeign<br/>UT-24"]
        T9["Transicao Invalida<br/>UT-25, UT-26"]
        T10["Reprovado → WorkflowAprovador<br/>UT-27"]
    end

    style T1 fill:#4CAF50,color:#fff
    style T2 fill:#4CAF50,color:#fff
    style T3 fill:#4CAF50,color:#fff
    style T4 fill:#4CAF50,color:#fff
    style T5 fill:#4CAF50,color:#fff
    style T6 fill:#4CAF50,color:#fff
    style T7 fill:#4CAF50,color:#fff
    style T8 fill:#4CAF50,color:#fff
    style T9 fill:#F44336,color:#fff
    style T10 fill:#4CAF50,color:#fff
```

---

[← Anterior: E3 — Gestao de Notas](E3-gestao-notas.md) | [Proximo: E5 — Geracao de PDF →](E5-geracao-pdf.md)
