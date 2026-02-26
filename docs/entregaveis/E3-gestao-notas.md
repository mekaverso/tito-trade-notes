<div align="center">

# Entregavel 3 — Gestao de Notas ND/NC

### TradeNotes — Formulario, Listagem, Detalhe e Anexos

[![Modulo](https://img.shields.io/badge/Modulo-TN__Core-F44336?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S2--S3-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-5-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-55-orange?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-11-purple?style=flat-square)]()

</div>

---

[← Anterior: E2 — Dados Mestres](E2-dados-mestres.md) | [Proximo: E4 — Workflow de Aprovacao →](E4-workflow-aprovacao.md)

---

## Visao Geral

O Entregavel 3 implementa o **nucleo funcional** do TradeNotes: o formulario de criacao/edicao de Notas de Debito e Credito, a listagem com filtros, a tela de detalhe e o gerenciamento de anexos. Todas as funcionalidades residem no modulo **TN_Core** e dependem de E1 (Identidade) e E2 (Dados Mestres).

```mermaid
graph LR
    E2["E2<br/>Dados Mestres"] --> E3["E3<br/>Gestao de Notas"]
    E3 --> E4["E4<br/>Workflow"]
    E3 --> E5["E5<br/>PDF"]

    style E2 fill:#2196F3,color:#fff
    style E3 fill:#F44336,color:#fff
    style E4 fill:#FF9800,color:#fff
    style E5 fill:#9C27B0,color:#fff
```

---

## Indice de Items

| # | Item | Energy | BI | UI | Artefato Principal |
|---|---|---|---|---|---|
| 3.1 | [Criar Nota](#item-31--criar-nota) | 21 | 10 | 10 | Page `Note_Create` |
| 3.2 | [Editar Nota](#item-32--editar-nota) | 8 | — | — | Reutiliza `Note_Create` |
| 3.3 | [Listagem / Filtros](#item-33--listagem--filtros) | 8 | — | — | Page `Note_List` |
| 3.4 | [Detalhe da Nota](#item-34--detalhe-da-nota) | 13 | — | — | Page `Note_Detail` |
| 3.5 | [Anexos](#item-35--anexos) | 5 | — | — | Entity `Attachment` |
| **Total** | | **55** | | | |

---

## Item 3.1 — Criar Nota

[![Energy](https://img.shields.io/badge/Energy-21-orange?style=flat-square)]()
[![BI](https://img.shields.io/badge/BI-10-blue?style=flat-square)]()
[![UI](https://img.shields.io/badge/UI-10-green?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-9-purple?style=flat-square)]()

### Descricao

Formulario completo de criacao de Nota (ND ou NC) com 6 secoes agrupadas em Group Boxes. O criador preenche todos os campos obrigatorios, pode salvar como rascunho ou submeter diretamente para aprovacao.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Page** | `Note_Create` | Pagina principal com Data View + 6 Group Boxes |
| **Microflow** | `ACT_Note_NewDraft` | Cria objeto Note com Status = NovaSolicitacao e abre Note_Create |
| **Microflow** | `ACT_Note_Save` | Salva a nota como rascunho (commit sem submissao) |
| **Microflow** | `ACT_Note_SaveAndSubmit` | Valida campos, salva e dispara submissao (chama ACT_Note_SubmitForApproval) |
| **Microflow** | `VAL_Note_RequiredFields` | Valida todos os campos obrigatorios; retorna Boolean + Validation Feedback |
| **Microflow** | `BCE_Note_SetTimestamps` | Before Commit Event: define CreatedAt (se novo) e UpdatedAt |
| **Nanoflow** | `NFO_Note_OnChangeType` | On-change do campo NoteType — ajusta labels e visibilidade |
| **Nanoflow** | `NFO_Note_OnChangeDealerSupplier` | On-change do Combo Box — preenche SAPCode e ECommerceCode |
| **Nanoflow** | `NFO_Note_OnChangePartnerCompany` | On-change — preenche contas contabeis automaticamente (Intercompany) |
| **Nanoflow** | `NFO_Note_OnChangeCountry` | On-change — filtra moedas disponiveis para o pais selecionado |
| **Nanoflow** | `NFO_Note_OnChangeValue` | On-change — valida Value > 0 em tempo real |

### Estrutura da Pagina Note_Create

```mermaid
graph TD
    PAGE["Page: Note_Create<br/>Layout: TN_ResponsiveLayout"]
    PAGE --> DV["Data View<br/>Source: ACT_Note_NewDraft (new) /<br/>Context Object (edit)"]

    DV --> GB1["Group Box 1: Tipo da Nota"]
    DV --> GB2["Group Box 2: Dealer / Fornecedor"]
    DV --> GB3["Group Box 3: Localizacao / Moeda"]
    DV --> GB4["Group Box 4: Dados Contabeis"]
    DV --> GB5["Group Box 5: Motivacao"]
    DV --> GB6["Group Box 6: Anexos"]
    DV --> BTN["Action Buttons"]

    GB1 --> GB1_1["Radio Buttons: NoteType (ND/NC)"]
    GB1 --> GB1_2["Radio Buttons: DealerSupplierType"]
    GB1 --> GB1_3["Radio Buttons: ApplicationMode"]

    GB2 --> GB2_1["Combo Box: DealerSupplier<br/>(autocomplete + NFO_Note_OnChangeDealerSupplier)"]
    GB2 --> GB2_2["Text Box: SAPCode (read-only)"]
    GB2 --> GB2_3["Text Box: ECommerceCode (read-only)"]

    GB3 --> GB3_1["Combo Box: Country<br/>(NFO_Note_OnChangeCountry)"]
    GB3 --> GB3_2["Combo Box: Currency"]
    GB3 --> GB3_3["Combo Box: BusinessLocation"]
    GB3 --> GB3_4["Combo Box: PartnerCompany<br/>(NFO_Note_OnChangePartnerCompany)"]

    GB4 --> GB4_1["Combo Box: GeneralAccount"]
    GB4 --> GB4_2["Combo Box: SupplierAccount"]
    GB4 --> GB4_3["Combo Box: ClientAccount"]
    GB4 --> GB4_4["Combo Box: ProfitCenter"]
    GB4 --> GB4_5["Combo Box: CostCenter"]
    GB4 --> GB4_6["Combo Box: BankDetail"]
    GB4 --> GB4_7["Decimal Input: Value<br/>(NFO_Note_OnChangeValue)"]

    GB5 --> GB5_1["Text Area: Motivation (obrigatorio)"]
    GB5 --> GB5_2["Text Area: Observations (opcional)"]
    GB5 --> GB5_3["Text Box: MaterialCode (opcional)"]

    GB6 --> GB6_1["File Manager: Attachment<br/>(max 20MB, extensoes restritas)"]

    BTN --> BTN1["Button: Salvar Rascunho<br/>ACT_Note_Save"]
    BTN --> BTN2["Button: Salvar e Submeter<br/>ACT_Note_SaveAndSubmit"]
    BTN --> BTN3["Button: Cancelar"]

    style PAGE fill:#1a365d,color:#fff
    style DV fill:#2196F3,color:#fff
    style GB1 fill:#4CAF50,color:#fff
    style GB2 fill:#4CAF50,color:#fff
    style GB3 fill:#4CAF50,color:#fff
    style GB4 fill:#4CAF50,color:#fff
    style GB5 fill:#4CAF50,color:#fff
    style GB6 fill:#4CAF50,color:#fff
    style BTN fill:#FF9800,color:#fff
```

### Atividades

1. Criar a pagina `Note_Create` com layout responsivo `TN_ResponsiveLayout`
2. Configurar Data View com source `ACT_Note_NewDraft` (modo criacao) ou context object (modo edicao)
3. Implementar 6 Group Boxes com os widgets especificados acima
4. Implementar `ACT_Note_NewDraft` — cria objeto Note com defaults (Status=NovaSolicitacao, CreatedAt=now)
5. Implementar `ACT_Note_Save` — commit do objeto sem validacao obrigatoria
6. Implementar `ACT_Note_SaveAndSubmit` — chama `VAL_Note_RequiredFields`, se valido chama `ACT_Note_SubmitForApproval`
7. Implementar `VAL_Note_RequiredFields` — verifica campos: NoteType, DealerSupplier, Country, Currency, BusinessLocation, Value > 0, Motivation nao vazio
8. Implementar `BCE_Note_SetTimestamps` — Before Commit Event no Domain Model
9. Implementar Nanoflows de on-change para cada campo que dispara logica client-side
10. Configurar Page Access: Creator (allow), Admin (allow)

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Criador pode abrir o formulario e visualizar 6 secoes agrupadas |
| CA-02 | Selecionar Dealer/Fornecedor preenche automaticamente SAPCode e ECommerceCode |
| CA-03 | Selecionar PartnerCompany Intercompany preenche automaticamente contas contabeis |
| CA-04 | Botao "Salvar Rascunho" grava a nota com Status = NovaSolicitacao |
| CA-05 | Botao "Salvar e Submeter" valida campos obrigatorios antes de submeter |
| CA-06 | Validation Feedback exibido para cada campo obrigatorio nao preenchido |
| CA-07 | Value aceita apenas valores > 0 |
| CA-08 | BCE_Note_SetTimestamps define CreatedAt e UpdatedAt corretamente |
| CA-09 | Analista NAO consegue acessar a pagina Note_Create (Page Access negado) |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-01 | `TEST_Core_CreateNoteND_Valid` | Criacao de ND com todos os campos obrigatorios |
| UT-02 | `TEST_Core_CreateNoteNC_Valid` | Criacao de NC com todos os campos obrigatorios |
| UT-03 | `TEST_Core_CreateNote_MissingRequired` | VAL rejeita nota incompleta |
| UT-04 | `TEST_Core_CreateNote_ValueZero` | Validation Rule rejeita Value = 0 |
| UT-05 | `TEST_Core_CreateNote_ValueNegative` | Validation Rule rejeita Value < 0 |
| UT-06 | `TEST_Core_CreateNote_OutOfPeriod` | RULE_IsWithinPeriod retorna ForaPeriodo |
| UT-07 | `TEST_Core_CreateNote_WithinPeriod` | RULE_IsWithinPeriod retorna NovaSolicitacao |
| UT-08 | `TEST_Core_EditNote_AllowedStatus` | Edicao permitida em status editaveis |
| UT-09 | `TEST_Core_EditNote_ForbiddenStatus` | Edicao bloqueada em status nao editaveis |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Criar ND com todos os campos | Criador logado, dados mestres cadastrados | Preencher todos os campos e clicar "Salvar Rascunho" | Nota criada com Status=NovaSolicitacao, NoteNumber gerado |
| CT-02 | Criar NC intercompany | Criador logado, PartnerCompany com contas | Selecionar tipo NC, selecionar PartnerCompany intercompany | Contas contabeis preenchidas automaticamente |
| CT-03 | Submeter nota incompleta | Nota sem Motivation preenchido | Clicar "Salvar e Submeter" | Validation Feedback indicando campo obrigatorio |
| CT-04 | Submeter nota com Value = 0 | Nota com Value = 0 | Clicar "Salvar e Submeter" | Validation Feedback: "Valor deve ser maior que zero" |
| CT-05 | Criar nota fora do periodo | Data atual > dia 25 | Criar nova nota | Status automaticamente definido como ForaPeriodo |
| CT-06 | Selecionar Dealer no Combo Box | Combo Box de DealerSupplier | Selecionar um Dealer | SAPCode e ECommerceCode preenchidos read-only |
| CT-07 | Analista tenta criar nota | Logado como Analista | Tentar navegar para Note_Create | Acesso negado (Page Access) |

---

## Item 3.2 — Editar Nota

[![Energy](https://img.shields.io/badge/Energy-8-orange?style=flat-square)]()
[![Testes](https://img.shields.io/badge/Unit_Tests-2-purple?style=flat-square)]()

### Descricao

Reutiliza a pagina `Note_Create` em modo de edicao. O sistema verifica se a nota esta em status editavel antes de permitir a abertura. A edicao e restrita a notas com Status em `NovaSolicitacao`, `Reprovado` ou `ForaPeriodo`.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Page** | `Note_Create` | Reutilizada — Data View recebe context object (nota existente) |
| **Nanoflow** | `NFO_Note_CanEdit` | Verifica se Status permite edicao; usado em Conditional Visibility |
| **Entity Access** | XPath `Note` (Creator) | `[Status = 'NovaSolicitacao' or Status = 'Reprovado' or Status = 'ForaPeriodo']` |
| **Rule** | `RULE_CanEditNote` | `$Status = NovaSolicitacao OR $Status = Reprovado OR $Status = ForaPeriodo` |

### Atividades

1. Configurar Data View de `Note_Create` para aceitar context object (nota existente) em modo edicao
2. Implementar `NFO_Note_CanEdit` — consulta RULE_CanEditNote e retorna Boolean
3. Configurar Entity Access Rule para Creator com XPath restritivo nos campos Write
4. Aplicar Conditional Visibility nos botoes: exibir "Salvar" e "Submeter" apenas se editavel

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-10 | Criador pode editar nota em NovaSolicitacao |
| CA-11 | Criador pode editar nota em Reprovado |
| CA-12 | Criador pode editar nota em ForaPeriodo |
| CA-13 | Sistema bloqueia edicao de nota em WorkflowAprovador ou status posterior |
| CA-14 | Entity Access impede write em status nao editaveis (seguranca server-side) |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-08 | `TEST_Core_EditNote_AllowedStatus` | Edicao permitida em status NovaSolicitacao, Reprovado, ForaPeriodo |
| UT-09 | `TEST_Core_EditNote_ForbiddenStatus` | Edicao bloqueada em WorkflowAprovador, AnaliseForeign, etc. |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-08 | Editar nota em NovaSolicitacao | Nota com Status=NovaSolicitacao | Abrir nota e modificar Value | Valor alterado e salvo com sucesso |
| CT-09 | Editar nota Reprovada | Nota com Status=Reprovado | Abrir nota, corrigir e resubmeter | Nota salva e submetida com sucesso |
| CT-10 | Tentar editar nota em WorkflowAprovador | Nota com Status=WorkflowAprovador | Tentar abrir em modo edicao | Campos desabilitados / acesso negado via Entity Access |

---

## Item 3.3 — Listagem / Filtros

[![Energy](https://img.shields.io/badge/Energy-8-orange?style=flat-square)]()

### Descricao

Pagina de listagem de notas com Data Grid 2, filtros inline e paginacao server-side. Cada role visualiza apenas as notas permitidas conforme Entity Access XPath.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Page** | `Note_List` | Pagina principal de listagem com Data Grid 2 |
| **Widget** | Data Grid 2 | Grid com colunas configuradas e paginacao server-side |
| **Widget** | Drop-Down Filter | Filtro por Status (Enum_NoteStatus) e NoteType (Enum_NoteType) |
| **Widget** | Text Filter | Filtro por NoteNumber e DealerSupplier Name |
| **Widget** | Date Filter | Filtro por CreatedAt (periodo de/ate) |
| **Entity Access** | XPath per role | Creator: `[TN_Core.Note_Creator = '[%CurrentUser%]']` |

### Colunas do Data Grid 2

| Coluna | Atributo/Associacao | Ordenavel | Filtro |
|---|---|---|---|
| Numero | `NoteNumber` | Sim | Text Filter |
| Tipo | `NoteType` | Sim | Drop-Down Filter |
| Status | `Status` | Sim | Drop-Down Filter |
| Dealer/Fornecedor | `Note_DealerSupplier/Name` | Sim | Text Filter |
| Valor | `Value` | Sim | — |
| Moeda | `Note_Currency/Code` | Nao | — |
| Data Criacao | `CreatedAt` | Sim | Date Filter |
| Acoes | Botao "Abrir" | — | — |

### Entity Access XPath por Role

| Role | XPath | Descricao |
|---|---|---|
| Creator | `[TN_Core.Note_Creator = '[%CurrentUser%]']` | Ve apenas notas que criou |
| Approver | `[TN_Core.Note_Approver = '[%CurrentUser%]' or TN_Core.Note_Creator = '[%CurrentUser%]']` | Ve notas atribuidas + proprias |
| Analyst | (sem restricao XPath) | Ve todas as notas |
| Admin | (sem restricao XPath) | Ve todas as notas |

### Atividades

1. Criar pagina `Note_List` com Data Grid 2 e Data Source = Database (Entity `Note`)
2. Configurar colunas conforme tabela acima
3. Adicionar filtros inline: Drop-Down Filter (Status, NoteType), Text Filter (NoteNumber, DealerSupplier), Date Filter (CreatedAt)
4. Configurar paginacao server-side com CONST_PaginationSize (20 itens por pagina)
5. Adicionar botao "Nova Nota" que chama `ACT_Note_NewDraft` (visivel apenas para Creator/Admin)
6. Configurar Entity Access XPath para cada Module Role
7. Configurar Page Access: todos os roles autenticados

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-15 | Listagem exibe notas com paginacao server-side (20 por pagina) |
| CA-16 | Filtro por Status funciona corretamente com Drop-Down Filter |
| CA-17 | Filtro por NoteType funciona corretamente com Drop-Down Filter |
| CA-18 | Filtro por NoteNumber funciona com busca parcial (Text Filter) |
| CA-19 | Filtro por data (CreatedAt) permite selecionar intervalo de/ate |
| CA-20 | Criador ve apenas suas notas (XPath validado) |
| CA-21 | Analista ve todas as notas |
| CA-22 | Combinacao de filtros funciona corretamente (AND logico) |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-11 | Listagem paginada | Mais de 20 notas no sistema | Abrir Note_List | Exibe 20 notas com controle de paginacao |
| CT-12 | Filtrar por Status | Notas em diferentes status | Selecionar "Reprovado" no Drop-Down | Apenas notas com Status=Reprovado exibidas |
| CT-13 | Filtrar por periodo | Notas em diferentes datas | Selecionar intervalo de datas | Apenas notas dentro do periodo exibidas |
| CT-14 | Criador ve apenas suas notas | Duas notas de criadores diferentes | Logar como Criador A | Apenas notas do Criador A exibidas |
| CT-15 | Analista ve todas as notas | Notas de multiplos criadores | Logar como Analista | Todas as notas exibidas |

---

## Item 3.4 — Detalhe da Nota

[![Energy](https://img.shields.io/badge/Energy-13-orange?style=flat-square)]()

### Descricao

Pagina de visualizacao detalhada da nota com 4 abas (Tab Container), snippet de botoes de acao com visibilidade condicional por status e role, e exibicao completa de todas as informacoes da nota.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Page** | `Note_Detail` | Pagina de detalhe com Tab Container (4 abas) |
| **Snippet** | `SNP_Note_ActionButtons` | Snippet com botoes de acao e Conditional Visibility |
| **Snippet** | `SNP_Note_StatusBadge` | Badge visual do status atual (cor por Enum) |
| **Nanoflow** | `NFO_Note_CanEdit` | Visibilidade condicional para botao "Editar" |
| **Nanoflow** | `NFO_Note_CanSubmit` | Visibilidade condicional para botao "Submeter" |

### Estrutura da Pagina Note_Detail

```mermaid
graph TD
    PAGE["Page: Note_Detail<br/>Layout: TN_ResponsiveLayout"]
    PAGE --> HEADER["Header Section"]
    PAGE --> TABS["Tab Container"]
    PAGE --> ACTIONS["SNP_Note_ActionButtons"]

    HEADER --> H1["SNP_Note_StatusBadge"]
    HEADER --> H2["NoteNumber + NoteType"]
    HEADER --> H3["CreatedAt + Creator Name"]

    TABS --> TAB1["Tab 1: Geral"]
    TABS --> TAB2["Tab 2: Contabil"]
    TABS --> TAB3["Tab 3: Motivacao / Anexos"]
    TABS --> TAB4["Tab 4: Historico"]

    TAB1 --> T1_1["NoteType + DealerSupplierType"]
    TAB1 --> T1_2["DealerSupplier (Name, SAPCode, ECommerceCode)"]
    TAB1 --> T1_3["Country + Currency + Value"]
    TAB1 --> T1_4["BusinessLocation + PartnerCompany"]
    TAB1 --> T1_5["ApplicationMode"]

    TAB2 --> T2_1["GeneralAccount"]
    TAB2 --> T2_2["SupplierAccount + ClientAccount"]
    TAB2 --> T2_3["ProfitCenter + CostCenter"]
    TAB2 --> T2_4["BankDetail"]
    TAB2 --> T2_5["SAPDocumentNumber + RegistrationDate"]

    TAB3 --> T3_1["Motivation (Text Area read-only)"]
    TAB3 --> T3_2["Observations"]
    TAB3 --> T3_3["MaterialCode"]
    TAB3 --> T3_4["List View: Attachments<br/>(download links)"]

    TAB4 --> T4_1["List View: StatusHistory"]
    TAB4 --> T4_2["FromStatus → ToStatus"]
    TAB4 --> T4_3["ChangedBy + Reason + CreatedAt"]

    ACTIONS --> A1["Button: Editar<br/>(NFO_Note_CanEdit)"]
    ACTIONS --> A2["Button: Submeter<br/>(NFO_Note_CanSubmit)"]
    ACTIONS --> A3["Button: Aprovar<br/>(Conditional: WorkflowAprovador + Approver)"]
    ACTIONS --> A4["Button: Reprovar<br/>(Conditional: WorkflowAprovador + Approver)"]
    ACTIONS --> A5["Botoes Analista<br/>(Conditional: AnaliseForeign + Analyst)"]
    ACTIONS --> A6["Button: Gerar PDF<br/>(Conditional: RegistradoSAP)"]

    style PAGE fill:#1a365d,color:#fff
    style TABS fill:#2196F3,color:#fff
    style HEADER fill:#607D8B,color:#fff
    style ACTIONS fill:#FF9800,color:#fff
    style TAB1 fill:#4CAF50,color:#fff
    style TAB2 fill:#4CAF50,color:#fff
    style TAB3 fill:#4CAF50,color:#fff
    style TAB4 fill:#4CAF50,color:#fff
```

### SNP_Note_ActionButtons — Conditional Visibility

| Botao | Visivel Quando (Status) | Visivel Para (Role) | Microflow/Acao |
|---|---|---|---|
| Editar | NovaSolicitacao, Reprovado, ForaPeriodo | Creator, Admin | Abre `Note_Create` em modo edicao |
| Submeter | NovaSolicitacao, Reprovado | Creator | `ACT_Note_SubmitForApproval` |
| Aprovar | WorkflowAprovador | Approver | `ACT_Note_Approve` (via Workflow) |
| Reprovar | WorkflowAprovador | Approver | `ACT_Note_Reject` (via Workflow) |
| Aprovar Registro | AnaliseForeign | Analyst | `ACT_Note_ApproveRegistration` |
| Enviar Trade Finance | AnaliseForeign | Analyst | `ACT_Note_SendTradeFinance` |
| Pendencia Contabil | AnaliseForeign | Analyst | `ACT_Note_PendencyAccounting` |
| Reprovar (Analista) | AnaliseForeign | Analyst | `ACT_Note_RejectAnalyst` |
| Registrar SAP | AprovadoRegistro | Analyst | `ACT_Note_RegisterSAP` |
| Gerar PDF | RegistradoSAP | Analyst, Creator | `ACT_Note_GeneratePDF` |

### Atividades

1. Criar pagina `Note_Detail` com Header Section + Tab Container (4 abas)
2. Implementar `SNP_Note_StatusBadge` com Dynamic Classes por Enum_NoteStatus
3. Implementar Tab 1 (Geral) com dados de identificacao, dealer/fornecedor e localizacao
4. Implementar Tab 2 (Contabil) com contas, centros de custo e dados SAP
5. Implementar Tab 3 (Motivacao/Anexos) com textos e lista de anexos com download
6. Implementar Tab 4 (Historico) com List View de StatusHistory ordenado por CreatedAt desc
7. Implementar `SNP_Note_ActionButtons` com Conditional Visibility por Status e Role
8. Configurar Page Access: todos os roles autenticados
9. Implementar navegacao do botao "Abrir" da listagem para esta pagina

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-23 | Pagina exibe 4 abas com todas as informacoes da nota |
| CA-24 | StatusBadge exibe cor correta conforme Enum_NoteStatus |
| CA-25 | Tab Historico exibe todas as transicoes de status em ordem cronologica decrescente |
| CA-26 | Botoes de acao exibidos apenas quando permitido pelo status e role |
| CA-27 | Criador ve botao "Editar" apenas em status editaveis |
| CA-28 | Aprovador ve botoes "Aprovar"/"Reprovar" apenas em WorkflowAprovador |
| CA-29 | Analista ve botoes de acao apenas em status correspondentes |
| CA-30 | Anexos exibidos com links de download funcionais |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-16 | Visualizar nota em NovaSolicitacao | Nota com Status=NovaSolicitacao | Abrir detalhe como Criador | Botoes "Editar" e "Submeter" visiveis |
| CT-17 | Visualizar nota em WorkflowAprovador | Nota com Status=WorkflowAprovador | Abrir detalhe como Aprovador | Botoes "Aprovar" e "Reprovar" visiveis |
| CT-18 | Visualizar nota em AnaliseForeign | Nota com Status=AnaliseForeign | Abrir detalhe como Analista | Botoes do analista visiveis |
| CT-19 | Verificar historico de transicoes | Nota com 3+ transicoes de status | Abrir aba Historico | Todas as transicoes exibidas em ordem desc |
| CT-20 | Verificar condicionalidade para Criador | Nota em AnaliseForeign | Abrir detalhe como Criador | Nenhum botao de acao visivel (somente leitura) |

---

## Item 3.5 — Anexos

[![Energy](https://img.shields.io/badge/Energy-5-orange?style=flat-square)]()

### Descricao

Gerenciamento de arquivos anexos a uma nota. A entidade `Attachment` generaliza `System.FileDocument` e permite upload via File Manager widget com restricoes de tipo e tamanho.

### Artefatos Mendix

| Tipo | Nome | Descricao |
|---|---|---|
| **Entity** | `Attachment` | Generaliza `System.FileDocument`; associacao `Note_Attachment` (1-*) |
| **Widget** | File Manager | Upload de arquivos com restricoes |
| **Constant** | `CONST_MaxFileSize` | 20971520 (20 MB) |
| **Constant** | `CONST_MaxFilesPerUpload` | 10 |

### Entidade Attachment

```mermaid
erDiagram
    Note ||--o{ Attachment : "Note_Attachment (1-*)"

    Attachment {
        String FileName
        String MimeType
        Long FileSize
    }

    SystemFileDocument {
        Binary Contents
        String Name
    }

    Attachment ||--|| SystemFileDocument : "generalization"

    style Attachment fill:#F44336,color:#fff
```

### Extensoes Permitidas

| Categoria | Extensoes |
|---|---|
| Documentos | `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx` |
| Imagens | `.jpg`, `.jpeg`, `.png` |
| Compactados | `.zip` |

### Atividades

1. Criar entidade `Attachment` com generalizacao de `System.FileDocument`
2. Criar associacao `Note_Attachment` (Note 1 — * Attachment)
3. Adicionar atributos: FileName (String), MimeType (String), FileSize (Long)
4. Configurar File Manager widget no Group Box 6 da pagina `Note_Create`
5. Configurar extensoes permitidas e tamanho maximo (CONST_MaxFileSize = 20MB)
6. Implementar lista de anexos na Tab 3 (Motivacao/Anexos) de `Note_Detail` com links de download
7. Configurar Entity Access: Creator (create, read, delete em notas proprias), Analyst (read), Admin (full)

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-31 | Upload de arquivo PDF, DOCX, XLSX funciona corretamente |
| CA-32 | Upload de arquivo maior que 20MB e rejeitado |
| CA-33 | Upload de arquivo com extensao nao permitida e rejeitado |
| CA-34 | Anexos exibidos na aba Motivacao/Anexos com nome, tamanho e link de download |
| CA-35 | Criador pode deletar anexos em notas editaveis |
| CA-36 | Analista pode visualizar e baixar anexos, mas nao deletar |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-21 | Upload de PDF valido | Nota em modo edicao | Upload de arquivo .pdf com 5MB | Arquivo salvo e exibido na lista |
| CT-22 | Upload excedendo 20MB | Nota em modo edicao | Upload de arquivo com 25MB | Erro: tamanho maximo excedido |
| CT-23 | Upload de extensao invalida | Nota em modo edicao | Upload de arquivo .exe | Erro: extensao nao permitida |
| CT-24 | Download de anexo | Nota com anexos no detalhe | Clicar em link de download | Arquivo baixado corretamente |
| CT-25 | Deletar anexo como Criador | Nota editavel com anexos | Clicar em "Remover" no anexo | Anexo removido da lista |

---

## Resumo de Artefatos — E3

```mermaid
pie title Distribuicao de Energy por Item
    "3.1 Criar Nota (21)" : 21
    "3.2 Editar Nota (8)" : 8
    "3.3 Listagem (8)" : 8
    "3.4 Detalhe (13)" : 13
    "3.5 Anexos (5)" : 5
```

| Tipo | Quantidade | Artefatos |
|---|---|---|
| Pages | 3 | `Note_Create`, `Note_List`, `Note_Detail` |
| Microflows | 5 | `ACT_Note_NewDraft`, `ACT_Note_Save`, `ACT_Note_SaveAndSubmit`, `VAL_Note_RequiredFields`, `BCE_Note_SetTimestamps` |
| Nanoflows | 6 | `NFO_Note_OnChangeType`, `NFO_Note_OnChangeDealerSupplier`, `NFO_Note_OnChangePartnerCompany`, `NFO_Note_OnChangeCountry`, `NFO_Note_OnChangeValue`, `NFO_Note_CanEdit`, `NFO_Note_CanSubmit` |
| Snippets | 2 | `SNP_Note_ActionButtons`, `SNP_Note_StatusBadge` |
| Entities | 1 | `Attachment` (gen. System.FileDocument) |
| Unit Tests | 9 | UT-01 a UT-09 |
| Casos de Teste | 25 | CT-01 a CT-25 |

---

[← Anterior: E2 — Dados Mestres](E2-dados-mestres.md) | [Proximo: E4 — Workflow de Aprovacao →](E4-workflow-aprovacao.md)
