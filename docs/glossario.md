<div align="center">

# Glossario Ubiquo

### TradeNotes — Termos do Dominio + Artefatos Mendix

[![Glossario](https://img.shields.io/badge/Linguagem-Ubiqua_(DDD)-blue?style=flat-square)]()
[![Termos](https://img.shields.io/badge/Termos-18+-purple?style=flat-square)]()
[![Mendix](https://img.shields.io/badge/Mendix-Studio_Pro_11-0CAFFF?style=flat-square&logo=mendix&logoColor=white)](https://www.mendix.com/)

</div>

---

[<< Voltar ao README](../README.md) | [Proximo: Apendices >>](apendices.md)

---

## 1. Objetivo

Este glossario define a **Linguagem Ubiqua** (Ubiquitous Language) do projeto TradeNotes, alinhando termos de negocio com artefatos Mendix. Todos os envolvidos — desenvolvedores, analistas, stakeholders — devem utilizar estes termos de forma consistente.

> **Principio DDD:** Uma linguagem compartilhada entre equipe tecnica e especialistas de dominio reduz ambiguidades e erros de comunicacao.

---

## 2. Glossario de Termos

| Termo | Definicao | Artefato Mendix |
|---|---|---|
| **ND (Nota de Debito)** | Documento que registra um debito internacional contra um dealer ou fornecedor. Tipo principal de nota do sistema legado SharePoint. | `Enum_NoteType.ND` |
| **NC (Nota de Credito)** | Documento que registra um credito internacional. Modulo novo que substitui o processo manual existente. | `Enum_NoteType.NC` |
| **Debt Note** | Documento PDF gerado para notas do tipo ND, enviado aos bancos para cobranca internacional. | `DT_DebtNote` (Document Template) |
| **Credit Note** | Documento PDF gerado para notas do tipo NC, enviado aos bancos para credito internacional. | `DT_CreditNote` (Document Template) |
| **Dealer** | Entidade comercial (concessionaria) contra a qual uma nota e emitida. Subcategoria de DealerSupplier. | `Enum_DealerSupplierType.Dealer` |
| **Fornecedor** | Entidade fornecedora contra a qual uma nota e emitida. Subcategoria de DealerSupplier. | `Enum_DealerSupplierType.Fornecedor` |
| **DOA (Delegation of Authority)** | Tabela que define quem pode aprovar notas com base no local de negocio e faixa de valor. Determina automaticamente o aprovador correto. | Entidade `DOA`, `SUB_DOA_ResolveApprover` |
| **Foreign Operations** | Area responsavel pela analise, validacao e registro de notas internacionais. Representa o papel do Analista no sistema. | User Role `Analista`, Module Role `Core.Analyst` |
| **Trade Finance** | Area financeira que recebe notas em casos especificos. Status intermediario no fluxo de aprovacao. | `Enum_NoteStatus.EnviadoTradeFinance` |
| **Modalidade de Aplicacao** | Define como o valor da nota sera aplicado: debitado em pagamento ou creditado em conta. | `Enum_ApplicationMode` (`DebitadoPagamento`, `CreditadoConta`) |
| **Intercompany** | Flag que indica se a empresa parceira e do mesmo grupo. Quando verdadeiro, preenche automaticamente contas contabeis. | `PartnerCompany.IsIntercompany`, `NFO_Note_OnChangePartnerCompany` |
| **Company Code** | Codigo unico que identifica a empresa parceira no SAP. Utilizado para integracao e rastreabilidade. | `PartnerCompany.CompanyCode` |
| **Local de Negocio** | Planta ou unidade de negocio a qual a nota esta vinculada. Utilizado na resolucao do aprovador via DOA. | Entidade `BusinessLocation` |
| **Fora do Periodo** | Status atribuido automaticamente quando uma nota e criada apos o dia de fechamento (dia 25). Pode ser resgatada pelo Analista. | `Enum_NoteStatus.ForaPeriodo`, `RULE_IsWithinPeriod` |
| **Conta Razao / Fornecedor / Cliente** | Classificacao de contas contabeis utilizadas na nota. Define o tipo de lancamento contabil associado. | `Enum_AccountType` (`Razao`, `Fornecedor`, `Cliente`) |
| **Centro de Lucro** | Unidade organizacional utilizada para fins de apuracao de resultado. Associada a nota para classificacao contabil. | Entidade `ProfitCenter` |
| **Centro de Custo** | Unidade organizacional utilizada para alocacao de custos. Associada a nota para classificacao contabil. | Entidade `CostCenter` |
| **Motivacao** | Justificativa obrigatoria que o Criador deve fornecer ao criar uma nota. Campo de texto livre sem limite de caracteres. | `Note.Motivation` (String, unlimited) |
| **Concordancia / Aceite** | Flag booleano que indica que o Criador concorda com os termos ao submeter a nota para aprovacao. | `Note.Agreement` (Boolean) |
| **StatusHistory** | Registro historico de todas as transicoes de status de uma nota, incluindo quem executou e quando. Criado automaticamente via After Commit Event. | Entidade `StatusHistory`, `ACE_Note_HandleStatusChange` |

---

## 3. Artefatos Mendix — Prefixos e Convencoes

Os artefatos Mendix seguem convencoes de nomenclatura rigidas que fazem parte da linguagem ubiqua do projeto:

### 3.1. Prefixos de Microflow

| Prefixo | Tipo | Descricao | Exemplo |
|---|---|---|---|
| `ACT_` | Action | Chamado por botao de pagina (acao do usuario) | `ACT_Note_Create`, `ACT_Note_SubmitForApproval` |
| `SUB_` | Sub-microflow | Logica reutilizavel chamada por outros microflows | `SUB_DOA_ResolveApprover`, `SUB_Email_SendWorkflow` |
| `VAL_` | Validation | Microflow de validacao que retorna Boolean | `VAL_Note_RequiredFields`, `VAL_Note_ValidateTransition` |
| `DS_` | Data Source | Data source para Data View, List View ou Data Grid | `DS_DealerSupplier_Search`, `DS_Note_ListForUser` |
| `ACE_` | After Commit Event | Event Handler executado apos commit de entidade | `ACE_Note_HandleStatusChange` |
| `BCE_` | Before Commit Event | Event Handler executado antes do commit de entidade | `BCE_Note_SetTimestamps` |

### 3.2. Prefixos de Nanoflow

| Prefixo | Tipo | Descricao | Exemplo |
|---|---|---|---|
| `NFO_` | Nanoflow | Logica client-side executada no navegador | `NFO_Note_ValidateFields`, `NFO_Note_OnChangePartnerCompany` |

### 3.3. Widgets Mendix Utilizados

| Widget | Uso no TradeNotes | Contexto |
|---|---|---|
| **Data View** | Exibicao e edicao de um unico objeto (Note, UserProfile, etc.) | Formularios de criacao/edicao, paginas de detalhe |
| **Data Grid 2** | Listagem paginada com filtros, ordenacao e busca | Listagem de notas, overview pages de administracao |
| **Combo Box** | Selecao de valores em dropdown com associacao ou enumeracao | Selecao de pais, moeda, dealer/fornecedor, tipo de conta |
| **Document Template** | Template para geracao de PDF com layout estruturado | `DT_DebtNote`, `DT_CreditNote` |

---

## 4. Mapa Visual — Termos do Dominio

```mermaid
graph TD
    subgraph Notas
        ND["ND<br/>Nota de Debito"]
        NC["NC<br/>Nota de Credito"]
    end

    subgraph Entidades Relacionadas
        DS["Dealer / Fornecedor"]
        PC["Partner Company<br/>(Intercompany)"]
        BL["Local de Negocio"]
        DOA["DOA<br/>Delegation of Authority"]
    end

    subgraph Classificacao Contabil
        CT["Conta Razao"]
        CF["Conta Fornecedor"]
        CC["Conta Cliente"]
        PF["Centro de Lucro"]
        CS["Centro de Custo"]
    end

    subgraph Fluxo
        MOT["Motivacao"]
        AGR["Concordancia"]
        TF["Trade Finance"]
        FO["Foreign Operations"]
        SH["StatusHistory"]
    end

    ND --> DS
    NC --> DS
    ND --> PC
    NC --> PC
    PC --> BL
    BL --> DOA
    ND --> CT & CF & CC
    NC --> CT & CF & CC
    ND --> PF & CS
    NC --> PF & CS
    ND --> MOT & AGR
    NC --> MOT & AGR
    FO --> TF
    FO --> SH

    style ND fill:#F44336,color:#fff
    style NC fill:#4CAF50,color:#fff
    style DOA fill:#FF9800,color:#fff
    style FO fill:#9C27B0,color:#fff
    style TF fill:#1a365d,color:#fff
```

---

## 5. Termos Tecnicos Mendix

| Termo Mendix | Definicao no Contexto TradeNotes |
|---|---|
| **Persistable Entity** | Entidade armazenada no banco de dados (ex: `Note`, `DealerSupplier`, `DOA`) |
| **Non-Persistable Entity (NPE)** | Entidade temporaria em memoria, usada para formularios de busca e agregacoes de dashboard |
| **Enumeration** | Conjunto fixo de valores definidos em design-time (ex: `Enum_NoteType`, `Enum_NoteStatus`) |
| **Association** | Relacionamento entre entidades no Domain Model (ex: `Note_Country`, `Note_DealerSupplier`) |
| **XPath** | Linguagem de consulta usada em Entity Access Rules e Data Sources para filtrar objetos |
| **User Role** | Perfil de acesso no nivel da aplicacao (ex: Criador, Aprovador, Analista, Admin) |
| **Module Role** | Perfil de acesso no nivel do modulo, mapeado para User Roles (ex: `Core.Creator`, `Core.Analyst`) |
| **Workflow** | Motor de orquestracao nativo do Mendix para processos multi-step (ex: `WF_NoteApproval`) |
| **User Task** | Tarefa humana dentro de um Workflow que exige acao manual (ex: aprovar/reprovar nota) |
| **Scheduled Event** | Processo executado periodicamente pelo runtime (ex: `SE_CheckPendingNotifications`) |
| **Snippet** | Fragmento reutilizavel de UI, compartilhado entre paginas (ex: `SNP_Note_StatusBadge`) |
| **Building Block** | Componente de UI pre-montado reutilizavel em multiplas paginas |
| **Constant** | Valor configuravel em deploy-time (ex: `CONST_ClosingDay`, `CONST_MaxFileSize`) |
| **Rule** | Microflow especial que retorna Boolean, reutilizavel em expressoes (ex: `RULE_IsWithinPeriod`) |

---

[<< Voltar ao README](../README.md) | [Proximo: Apendices >>](apendices.md)
