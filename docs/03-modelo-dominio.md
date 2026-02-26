<div align="center">

# Modelo de Dominio (Domain Model)

### TradeNotes — Entidades, Associacoes, Enumeracoes e Regras

[![Entidades](https://img.shields.io/badge/Persistable-14_Entidades-blue?style=flat-square)]()
[![NPE](https://img.shields.io/badge/NPE-6_Entidades-purple?style=flat-square)]()
[![Enums](https://img.shields.io/badge/Enumeracoes-5-orange?style=flat-square)]()

</div>

---

[← Voltar ao README](../README.md) | [Anterior: Arquitetura Modular](02-arquitetura-modular.md) | [Proximo: Estrategia de Testes →](04-estrategia-testes.md)

---

## 1. Visao Geral do Domain Model

```mermaid
erDiagram
    Note ||--o{ Attachment : "1-*"
    Note ||--o{ StatusHistory : "1-*"
    Note }o--|| UserProfile : "Note_Creator"
    Note }o--|| UserProfile : "Note_Approver"
    Note }o--|| Country : "Note_Country"
    Note }o--|| Currency : "Note_Currency"
    Note }o--|| DealerSupplier : "Note_DealerSupplier"
    Note }o--|| PartnerCompany : "Note_PartnerCompany"
    Note }o--|| BusinessLocation : "Note_BusinessLocation"
    Note }o--|| ProfitCenter : "Note_ProfitCenter"
    Note }o--|| CostCenter : "Note_CostCenter"
    Note }o--|| Account : "Note_GeneralAccount"
    Note }o--|| Account : "Note_SupplierAccount"
    Note }o--|| Account : "Note_ClientAccount"
    Note }o--|| BankDetail : "Note_BankDetail"
    DealerSupplier }o--|| Country : "DS_Country"
    PartnerCompany }o--|| Account : "PC_ClientAccount"
    PartnerCompany }o--|| Account : "PC_SupplierAccount"
    DOA }o--|| UserProfile : "DOA_Approver"
    DOA }o--|| BusinessLocation : "DOA_BusinessLocation"
    UserProfile }o--|| BusinessLocation : "UP_BusinessLocation"
    StatusHistory }o--|| UserProfile : "SH_ChangedBy"

    Note {
        AutoNumber NoteNumber
        Enum NoteType
        Enum Status
        Enum ApplicationMode
        Decimal Value
        String Motivation
        DateTime CreatedAt
    }

    Attachment {
        String FileName
        String MimeType
        Long FileSize
    }

    StatusHistory {
        Enum FromStatus
        Enum ToStatus
        String Reason
        DateTime CreatedAt
    }

    UserProfile {
        String Department
        String Division
        String CNPJ
        Boolean IsActive
    }

    Country {
        String Name
        String Code
        Boolean IsActive
    }

    Currency {
        String Name
        String Code
        String Symbol
    }

    DealerSupplier {
        String Name
        Enum Type
        String SAPCode
        String ECommerceCode
    }

    DOA {
        Decimal MinValue
        Decimal MaxValue
        Boolean IsActive
    }
```

---

## 2. Enumeracoes Globais (TN_Commons)

### Enum_NoteType

| Valor | Caption |
|---|---|
| `ND` | Nota de Debito |
| `NC` | Nota de Credito |

### Enum_NoteStatus

```mermaid
graph LR
    NS[NovaSolicitacao<br/>🔵 Azul] --> WA[WorkflowAprovador<br/>🟠 Laranja]
    WA -->|Aprovado| AF[AnaliseForeign<br/>🟣 Roxo]
    WA -->|Reprovado| RP[Reprovado<br/>🔴 Vermelho]
    AF --> AR[AprovadoRegistro<br/>🟢 Verde-claro]
    AF --> ETF[EnviadoTradeFinance<br/>🔵 Azul-escuro]
    AF --> PC[PendenciaContabil<br/>🟡 Amarelo]
    AF --> RP
    AR --> RS[RegistradoSAP<br/>✅ Verde]
    NS -.->|Fora periodo| FP[ForaPeriodo<br/>⚪ Cinza]

    style NS fill:#2196F3,color:#fff
    style WA fill:#FF9800,color:#fff
    style AF fill:#9C27B0,color:#fff
    style AR fill:#8BC34A,color:#fff
    style RP fill:#F44336,color:#fff
    style ETF fill:#1a365d,color:#fff
    style PC fill:#FFC107,color:#333
    style RS fill:#4CAF50,color:#fff
    style FP fill:#9E9E9E,color:#fff
```

| Valor | Caption | Cor (Badge) |
|---|---|---|
| `NovaSolicitacao` | Nova Solicitacao | Azul |
| `WorkflowAprovador` | Aguardando Aprovador | Laranja |
| `AnaliseForeign` | Analise Foreign Ops | Roxo |
| `AprovadoRegistro` | Aprovado para Registro | Verde-claro |
| `Reprovado` | Reprovado | Vermelho |
| `EnviadoTradeFinance` | Enviado ao Trade Finance | Azul-escuro |
| `PendenciaContabil` | Pendencia Contabil | Amarelo |
| `RegistradoSAP` | Registrado no SAP | Verde |
| `ForaPeriodo` | Fora do Periodo | Cinza |

### Enum_ApplicationMode

| Valor | Caption |
|---|---|
| `DebitadoPagamento` | Debitado em Pagamento |
| `CreditadoConta` | Creditado em Conta |

### Enum_DealerSupplierType

| Valor | Caption |
|---|---|
| `Dealer` | Dealer |
| `Fornecedor` | Fornecedor |

### Enum_AccountType

| Valor | Caption |
|---|---|
| `Razao` | Conta Razao |
| `Fornecedor` | Conta Fornecedor |
| `Cliente` | Conta Cliente |

---

## 3. Constants (Constantes Globais)

| Constante | Tipo | Valor Default | Descricao |
|---|---|---|---|
| `CONST_ClosingDay` | Integer | `25` | Dia de fechamento mensal |
| `CONST_MaxFileSize` | Integer | `20971520` | Tamanho maximo de arquivo (20MB) |
| `CONST_MaxFilesPerUpload` | Integer | `10` | Maximo de arquivos por upload |
| `CONST_NotificationPollingInterval` | Integer | `60` | Intervalo de polling em segundos |
| `CONST_PaginationSize` | Integer | `20` | Itens por pagina |
| `CONST_SMTPHost` | String | `""` | Host do servidor SMTP |
| `CONST_SMTPPort` | Integer | `587` | Porta SMTP |
| `CONST_SystemEmailFrom` | String | `tradenotes@cnh.com` | Email remetente |

---

## 4. Rules (Regras Reutilizaveis)

| Rule | Parametro | Retorno | Logica |
|---|---|---|---|
| `RULE_IsWithinPeriod` | `DateTime` | `Boolean` | `parseInteger(formatDateTime($Date, 'dd')) <= $CONST_ClosingDay` |
| `RULE_CanEditNote` | `Enum_NoteStatus` | `Boolean` | `$Status = NovaSolicitacao OR $Status = Reprovado OR $Status = ForaPeriodo` |
| `RULE_CanSubmitNote` | `Enum_NoteStatus` | `Boolean` | `$Status = NovaSolicitacao OR $Status = Reprovado` |

---

## 5. TN_Core — Entidade Note (Aggregate Root)

| Atributo | Tipo | Descricao |
|---|---|---|
| `NoteNumber` | AutoNumber | Numero sequencial unico |
| `NoteType` | Enum_NoteType | ND ou NC |
| `Status` | Enum_NoteStatus | Status atual (default: NovaSolicitacao) |
| `ApplicationMode` | Enum_ApplicationMode | Modalidade de aplicacao |
| `DealerSupplierType` | Enum_DealerSupplierType | Tipo da entidade |
| `ECommerceCode` | String(20) | Codigo e-Commerce (auto-preenchido) |
| `SAPCode` | String(20) | Codigo SAP (auto-preenchido) |
| `Value` | Decimal | Valor da nota (> 0) |
| `Motivation` | String(unlimited) | Justificativa obrigatoria |
| `MaterialCode` | String(50) | Codigo do material (opcional) |
| `SAPDocumentNumber` | String(50) | Numero do doc. SAP (preenchido no registro) |
| `Observations` | String(unlimited) | Observacoes opcionais |
| `Agreement` | Boolean | Concordancia/aceite |
| `RegistrationDate` | DateTime | Data de registro SAP |
| `CreatedAt` | DateTime | Data de criacao (BCE) |
| `UpdatedAt` | DateTime | Data de atualizacao (BCE) |

### Access Rules — Note

| Module Role | Create | Read | Write | Delete |
|---|---|---|---|---|
| Creator | Sim | Proprias (XPath) | Proprias em status editavel | — |
| Approver | — | Atribuidas + Proprias | Status em WorkflowAprovador | — |
| Analyst | — | Todas | Status, SAPDocumentNumber, RegistrationDate | — |
| Admin | Sim | Todas | Todos os atributos | Sim |

### Event Handlers — Note

| Tipo | Microflow | Descricao |
|---|---|---|
| Before Commit | `BCE_Note_SetTimestamps` | Define `CreatedAt` (se novo) e `UpdatedAt` |
| After Commit | `ACE_Note_HandleStatusChange` | Se Status mudou → cria StatusHistory, chama Notifications |

---

## 6. Maquina de Estados — Enum_NoteStatus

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

---

## 7. Use Cases → Microflows

| # | Use Case | Microflow Principal | Modulo | Ator(es) |
|---|---|---|---|---|
| UC-01 | Autenticar Usuario | (Mendix Built-in Login) | TN_Identity | Todos |
| UC-02 | Criar Nota (ND/NC) | `ACT_Note_Create` | TN_Core | Criador |
| UC-03 | Editar Nota Rascunho | `ACT_Note_Save` | TN_Core | Criador |
| UC-04 | Submeter para Aprovacao | `ACT_Note_SubmitForApproval` | TN_Core | Criador |
| UC-05 | Aprovar Nota | `ACT_Note_Approve` | TN_Workflow | Aprovador |
| UC-06 | Reprovar Nota | `ACT_Note_Reject` | TN_Workflow | Aprovador, Analista |
| UC-07 | Analisar Nota | `ACT_Note_ChangeStatus` | TN_Workflow | Analista |
| UC-08 | Registrar no SAP | `ACT_Note_RegisterSAP` | TN_Workflow | Analista |
| UC-09 | Gerar PDF | `ACT_Note_GeneratePDF` | TN_Documents | Analista, Criador |
| UC-10 | Buscar Dealer/Fornecedor | `DS_DealerSupplier_Search` | TN_MasterData | Criador |
| UC-11 | Resolver Aprovador (DOA) | `SUB_DOA_ResolveApprover` | TN_MasterData | Sistema |

---

## 8. Regras de Negocio Invariantes

| ID | Regra | Enforcement Mendix |
|---|---|---|
| RN-01 | Nota criada apos dia 25 recebe status `ForaPeriodo` | `BCE_Note_SetTimestamps` → verifica `RULE_IsWithinPeriod` |
| RN-02 | Analista NAO pode criar notas | Entity Access Rule: Analyst sem Create em Note |
| RN-03 | Apenas notas editaveis podem ser modificadas | Entity Access Rule com XPath de Status |
| RN-04 | Campos obrigatorios impedem avanco no workflow | `VAL_Note_RequiredFields` + Validation Feedback |
| RN-05 | Dealer/Fornecedor deve estar cadastrado | Combo Box vinculado a associacao |
| RN-06 | Intercompany preenche automaticamente contas | `NFO_Note_OnChangePartnerCompany` |
| RN-07 | Aprovador resolvido pela DOA | `SUB_DOA_ResolveApprover` |
| RN-08 | Transicoes controladas por maquina de estados | `VAL_Note_ValidateTransition` |
| RN-09 | Valor > 0 | Validation Rule na entidade Note |
| RN-10 | E-mail a cada mudanca de status | `ACE_Note_HandleStatusChange` → `SUB_Email_SendWorkflow` |

---

[← Voltar ao README](../README.md) | [Anterior: Arquitetura Modular](02-arquitetura-modular.md) | [Proximo: Estrategia de Testes →](04-estrategia-testes.md)
