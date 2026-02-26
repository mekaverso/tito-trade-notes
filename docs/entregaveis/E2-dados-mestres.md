<div align="center">

# Entregavel 2 — Dados Mestres

### TradeNotes — CRUD de Referencia, Autocomplete, DOA e Intercompany

[![Modulo](https://img.shields.io/badge/Modulo-TN__MasterData-2196F3?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S1--S2-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-4-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-34-orange?style=flat-square)]()

</div>

---

[← Anterior: E1](E1-identidade-acesso.md) | [Proximo: E3 →](E3-gestao-notas.md)

---

## Visao Geral

O Entregavel 2 implementa todas as **entidades de referencia** (dados mestres) necessarias para o funcionamento do TradeNotes. Inclui CRUD administrativo, busca com autocomplete para dealers/fornecedores, logica de resolucao de aprovador via DOA e auto-preenchimento de contas intercompany.

| Metrica | Valor |
|---|---|
| Items de Backlog | **4** |
| Energy Total | **34** |
| BI Medio | **7.5** |
| UI Medio | **6.8** |
| Sprint | **S1-S2** |

---

## Modelo de Dominio — TN_MasterData

```mermaid
erDiagram
    Country ||--o{ DealerSupplier : "DS_Country"
    PartnerCompany }o--|| Account : "PC_ClientAccount"
    PartnerCompany }o--|| Account : "PC_SupplierAccount"
    DOA }o--|| UserProfile : "DOA_Approver"
    DOA }o--|| BusinessLocation : "DOA_BusinessLocation"

    Country {
        String Name
        String Code
        Boolean IsActive
    }

    Currency {
        String Name
        String Code
        String Symbol
        Boolean IsActive
    }

    PartnerCompany {
        String Name
        String Code
        Boolean IsIntercompany
        Boolean IsActive
    }

    BusinessLocation {
        String Name
        String Code
        Boolean IsActive
    }

    DealerSupplier {
        String Name
        Enum_DealerSupplierType Type
        String SAPCode
        String ECommerceCode
        Boolean IsActive
    }

    Account {
        String Code
        String Description
        Enum_AccountType Type
        Boolean IsActive
    }

    DOA {
        Decimal MinValue
        Decimal MaxValue
        Boolean IsActive
    }

    BankDetail {
        String BankName
        String BranchCode
        String AccountNumber
        String SWIFT
        Boolean IsActive
    }

    ProfitCenter {
        String Code
        String Description
        Boolean IsActive
    }

    CostCenter {
        String Code
        String Description
        Boolean IsActive
    }
```

---

## Fluxo de Dependencias — MasterData

```mermaid
graph TD
    subgraph "TN_MasterData — Entidades de Referencia"
        CO[Country] --> DS[DealerSupplier]
        PC[PartnerCompany] --> ACC[Account]
        BL[BusinessLocation] --> DOA[DOA]
        DOA --> UP[UserProfile<br/>TN_Identity]
    end

    subgraph "TN_Core — Consumidor"
        NOTE[Note]
    end

    DS -->|"Combo Box<br/>Autocomplete"| NOTE
    CO -->|Association| NOTE
    PC -->|"OnChange →<br/>Auto-fill contas"| NOTE
    BL -->|"OnChange →<br/>Resolve DOA"| NOTE
    ACC -->|Association| NOTE
    DOA -.->|"SUB_DOA_ResolveApprover"| NOTE

    style CO fill:#2196F3,color:#fff
    style DS fill:#2196F3,color:#fff
    style PC fill:#2196F3,color:#fff
    style BL fill:#2196F3,color:#fff
    style ACC fill:#2196F3,color:#fff
    style DOA fill:#FF9800,color:#fff
    style NOTE fill:#F44336,color:#fff
    style UP fill:#4CAF50,color:#fff
```

---

## Item 2.1 — CRUD de Referencia

> **Objetivo:** Criar as 10 entidades de dados mestres com Overview Pages para administracao, todas com soft-delete via `IsActive`.

### Entidades

| # | Entidade | Atributos-Chave | Associacoes |
|---|---|---|---|
| 1 | `Country` | Name, Code, IsActive | — |
| 2 | `Currency` | Name, Code, Symbol, IsActive | — |
| 3 | `PartnerCompany` | Name, Code, IsIntercompany, IsActive | PC_ClientAccount, PC_SupplierAccount |
| 4 | `BusinessLocation` | Name, Code, IsActive | — |
| 5 | `DealerSupplier` | Name, Type, SAPCode, ECommerceCode, IsActive | DS_Country |
| 6 | `Account` | Code, Description, Type, IsActive | — |
| 7 | `DOA` | MinValue, MaxValue, IsActive | DOA_Approver, DOA_BusinessLocation |
| 8 | `BankDetail` | BankName, BranchCode, AccountNumber, SWIFT, IsActive | — |
| 9 | `ProfitCenter` | Code, Description, IsActive | — |
| 10 | `CostCenter` | Code, Description, IsActive | — |

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Entidades (10) | Ver tabela acima | TN_MasterData | Todas com atributo `IsActive` para soft-delete |
| Pagina | `Country_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `Currency_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `PartnerCompany_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `BusinessLocation_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `DealerSupplier_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `Account_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `DOA_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `BankDetail_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `ProfitCenter_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Pagina | `CostCenter_Overview` | TN_MasterData | Data Grid 2 com busca, filtro e paginacao |
| Microflow | `ASU_MasterData_SeedInitialData` | TN_MasterData | After Startup: popula dados iniciais (paises, moedas, etc.) se banco vazio |

### Padrao de Overview Page

```mermaid
graph TD
    subgraph "Overview Page (Data Grid 2)"
        HEADER[Header com titulo e botao New]
        SEARCH[Search Bar com filtro por texto]
        GRID[Data Grid 2<br/>Colunas: Name, Code, IsActive]
        ACTIONS[Acoes: Edit | Deactivate]
        PAGINATION[Paginacao (CONST_PaginationSize = 20)]
    end

    HEADER --> SEARCH --> GRID --> ACTIONS
    GRID --> PAGINATION

    style HEADER fill:#1a365d,color:#fff
    style GRID fill:#2196F3,color:#fff
    style ACTIONS fill:#FF9800,color:#fff
```

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Criar 10 entidades no Domain Model com atributos e associacoes | Domain Model | G |
| 2 | Configurar Validation Rules (Name required, Code unique) | Domain Model | M |
| 3 | Criar 10 Overview Pages com Data Grid 2 | Pages | G |
| 4 | Criar paginas de New/Edit para cada entidade | Pages | G |
| 5 | Implementar soft-delete (toggle IsActive) em vez de Delete | Microflows | M |
| 6 | Implementar `ASU_MasterData_SeedInitialData` | Microflow | M |
| 7 | Configurar Entity Access Rules para Reader e Admin | Security | M |
| 8 | Configurar Page Access (Overview apenas para Admin e Analyst) | Security | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **13** |
| Business Impact (BI) | **8** |
| UI Complexity | **5** |
| ROE (BI / Energy) | **0.62** |

### Criterios de Aceitacao

- [ ] CA-2.1.1: 10 entidades criadas no Domain Model com todos os atributos especificados
- [ ] CA-2.1.2: Todas as entidades possuem atributo `IsActive` (default: true)
- [ ] CA-2.1.3: Overview Pages utilizam Data Grid 2 com busca, filtro e paginacao
- [ ] CA-2.1.4: Soft-delete: entidades desativadas (`IsActive = false`) nao aparecem em Combo Box mas permanecem no banco
- [ ] CA-2.1.5: `ASU_MasterData_SeedInitialData` popula dados iniciais na primeira execucao
- [ ] CA-2.1.6: Apenas Admin e Analyst podem acessar Overview Pages

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E2-01 | `TEST_MasterData_CreateCountry_Valid` | Country criado com Name e Code obrigatorios | AAA |
| UT-E2-02 | `TEST_MasterData_SoftDelete_DeactivatesEntity` | Toggle IsActive nao remove registro do banco | AAA |
| UT-E2-03 | `TEST_MasterData_SeedData_PopulatesIfEmpty` | Seed cria dados iniciais em banco vazio | AAA |
| UT-E2-04 | `TEST_MasterData_SeedData_SkipsIfExists` | Seed nao duplica dados em segunda execucao | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-2.1.1 | Criar Country valido | Admin logado | Preencher Name="Brazil", Code="BR" e salvar | Country criado com IsActive=true |
| CT-2.1.2 | Desativar Country | Country "Brazil" ativo | Clicar "Deactivate" | IsActive=false, nao aparece em Combo Box de Note |
| CT-2.1.3 | Listar entidades com paginacao | 25 Countries cadastrados | Acessar Country_Overview | 20 itens na primeira pagina, 5 na segunda |
| CT-2.1.4 | Buscar por nome no Data Grid | Entidades cadastradas | Digitar "Bra" na Search Bar | Apenas "Brazil" exibido |
| CT-2.1.5 | Seed de dados iniciais | Banco vazio, primeiro deploy | Iniciar aplicacao | Paises, moedas e dados basicos populados |

---

## Item 2.2 — Dealers/Fornecedores com Autocomplete

> **Objetivo:** Implementar busca com autocomplete via Combo Box para selecao de Dealer/Fornecedor no formulario de nota.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Microflow | `DS_DealerSupplier_Search` | TN_MasterData | Data Source para Combo Box: busca case-insensitive com filtro `IsActive = true` |
| Nanoflow | `NFO_Note_OnChangeDealerSupplier` | TN_Core | On Change: preenche SAPCode e ECommerceCode na Note a partir do Dealer selecionado |
| Nanoflow | `NFO_Note_OnChangeDealerType` | TN_Core | On Change: limpa Dealer selecionado ao trocar tipo (Dealer/Fornecedor) |
| Widget | Combo Box (DealerSupplier) | TN_Core | Combo Box com autocomplete vinculado a `DS_DealerSupplier_Search` |

### Fluxo de Autocomplete

```mermaid
sequenceDiagram
    actor U as Criador
    participant CB as Combo Box<br/>(DealerSupplier)
    participant DS as DS_DealerSupplier_Search<br/>(Microflow)
    participant DB as Database
    participant NF1 as NFO_Note_OnChangeDealerSupplier<br/>(Nanoflow)
    participant NOTE as Note<br/>(Formulario)

    U->>CB: Digita "Volks"
    CB->>DS: Chama Data Source com query "Volks"
    DS->>DB: XPath: [contains(Name, 'Volks')]<br/>[IsActive = true]<br/>[Type = $DealerSupplierType]
    DB-->>DS: Lista de DealerSupplier
    DS-->>CB: Exibe resultados no dropdown
    U->>CB: Seleciona "Volkswagen AG"
    CB->>NF1: On Change disparado
    NF1->>NOTE: Preenche SAPCode = "VW001"
    NF1->>NOTE: Preenche ECommerceCode = "ECOM-VW"
```

### Fluxo de Troca de Tipo

```mermaid
graph LR
    A["Criador troca tipo<br/>Dealer → Fornecedor"] --> B["NFO_Note_OnChangeDealerType"]
    B --> C["Limpa DealerSupplier selecionado"]
    B --> D["Limpa SAPCode e ECommerceCode"]
    C --> E["Combo Box reseta<br/>filtro com novo Type"]

    style A fill:#FF9800,color:#fff
    style B fill:#2196F3,color:#fff
    style E fill:#4CAF50,color:#fff
```

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Implementar `DS_DealerSupplier_Search` com XPath parametrizado | Microflow | M |
| 2 | Configurar Combo Box com Data Source e autocomplete | Widget Config | M |
| 3 | Implementar `NFO_Note_OnChangeDealerSupplier` | Nanoflow | M |
| 4 | Implementar `NFO_Note_OnChangeDealerType` com limpeza de campos | Nanoflow | P |
| 5 | Filtrar apenas registros com `IsActive = true` no XPath | Microflow | P |
| 6 | Testar busca case-insensitive com dados variados | Teste Manual | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **8** |
| Business Impact (BI) | **8** |
| UI Complexity | **8** |
| ROE (BI / Energy) | **1.00** |

### Criterios de Aceitacao

- [ ] CA-2.2.1: Combo Box exibe resultados conforme o usuario digita (autocomplete)
- [ ] CA-2.2.2: Busca e case-insensitive (digitar "volks" encontra "Volkswagen")
- [ ] CA-2.2.3: Apenas registros com `IsActive = true` aparecem na busca
- [ ] CA-2.2.4: Ao selecionar Dealer, SAPCode e ECommerceCode sao preenchidos automaticamente na Note
- [ ] CA-2.2.5: Ao trocar tipo (Dealer/Fornecedor), campo de selecao e reseta e codigos sao limpos
- [ ] CA-2.2.6: Combo Box filtra por `DealerSupplierType` correspondente ao tipo selecionado

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E2-05 | `TEST_MasterData_DealerSearch_CaseInsensitive` | Busca "volks" retorna "Volkswagen AG" | AAA |
| UT-E2-06 | `TEST_MasterData_DealerSearch_InactiveExcluded` | Dealer com IsActive=false nao aparece no resultado | AAA |
| UT-E2-07 | `TEST_MasterData_DealerSearch_FilterByType` | Busca com tipo "Dealer" nao retorna Fornecedores | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-2.2.1 | Autocomplete com 3 caracteres | Dealers cadastrados | Digitar "Vol" no Combo Box | Dropdown exibe "Volkswagen AG" e outros matches |
| CT-2.2.2 | Busca case-insensitive | Dealer "Volkswagen AG" ativo | Digitar "volks" (minusculo) | "Volkswagen AG" aparece no resultado |
| CT-2.2.3 | Dealer inativo nao aparece | Dealer "XYZ Corp" com IsActive=false | Buscar "XYZ" no Combo Box | Nenhum resultado |
| CT-2.2.4 | Preenchimento automatico de codigos | Dealer "Volkswagen AG" com SAPCode="VW001" | Selecionar "Volkswagen AG" | Note.SAPCode = "VW001", Note.ECommerceCode preenchido |
| CT-2.2.5 | Troca de tipo limpa selecao | Dealer selecionado | Trocar tipo para "Fornecedor" | Combo Box limpo, SAPCode e ECommerceCode vazios |

---

## Item 2.3 — Delegation of Authority (DOA)

> **Objetivo:** Implementar logica de resolucao automatica do aprovador com base na planta/local de negocio e valor da nota.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Entidade | `DOA` | TN_MasterData | MinValue, MaxValue, IsActive + associacoes DOA_Approver e DOA_BusinessLocation |
| Microflow | `SUB_DOA_ResolveApprover` | TN_MasterData | Recebe BusinessLocation + Value, retorna UserProfile do aprovador via XPath |
| Nanoflow | `NFO_Note_OnChangeBusinessLocation` | TN_Core | On Change: dispara resolucao do aprovador quando BusinessLocation e alterado |

### Logica de Resolucao — SUB_DOA_ResolveApprover

```mermaid
flowchart TD
    START([Start<br/>Params: BusinessLocation, Value]) --> QUERY

    QUERY["XPath Query:<br/>[DOA_BusinessLocation = $BusinessLocation]<br/>[MinValue <= $Value]<br/>[MaxValue >= $Value]<br/>[IsActive = true]"]

    QUERY --> CHECK{DOA encontrado?}

    CHECK -->|Sim| GET["Retrieve DOA_Approver<br/>(UserProfile)"]
    CHECK -->|Nao| EMPTY["Return empty<br/>(sem aprovador na faixa)"]

    GET --> ACTIVE{Approver IsActive?}
    ACTIVE -->|Sim| RETURN["Return UserProfile"]
    ACTIVE -->|Nao| EMPTY

    RETURN --> END_OK([End: Aprovador resolvido])
    EMPTY --> END_FAIL([End: Sem aprovador])

    style START fill:#4CAF50,color:#fff
    style QUERY fill:#2196F3,color:#fff
    style CHECK fill:#FF9800,color:#fff
    style RETURN fill:#4CAF50,color:#fff
    style EMPTY fill:#F44336,color:#fff
```

### Exemplo de Tabela DOA

| BusinessLocation | MinValue | MaxValue | Approver | IsActive |
|---|---|---|---|---|
| Curitiba | 0.00 | 50,000.00 | Joao Gestor | true |
| Curitiba | 50,000.01 | 200,000.00 | Ana Diretora | true |
| Sete Lagoas | 0.00 | 100,000.00 | Carlos Gestor | true |

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Criar entidade `DOA` com atributos e associacoes | Domain Model | P |
| 2 | Implementar `SUB_DOA_ResolveApprover` com XPath parametrizado | Microflow | G |
| 3 | Implementar `NFO_Note_OnChangeBusinessLocation` chamando SUB | Nanoflow | M |
| 4 | Tratar cenario sem aprovador na faixa (feedback ao usuario) | Microflow | M |
| 5 | Configurar Entity Access para DOA (Reader pode ler, Admin pode editar) | Security | P |
| 6 | Criar `DOA_Overview` page para administracao | Page | M |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **8** |
| Business Impact (BI) | **9** |
| UI Complexity | **7** |
| ROE (BI / Energy) | **1.13** |

### Criterios de Aceitacao

- [ ] CA-2.3.1: `SUB_DOA_ResolveApprover` retorna o aprovador correto para a combinacao BusinessLocation + Value
- [ ] CA-2.3.2: Se nao houver DOA para a faixa de valor, o campo Aprovador permanece vazio e o usuario e notificado
- [ ] CA-2.3.3: Apenas DOAs com `IsActive = true` sao considerados na resolucao
- [ ] CA-2.3.4: Ao mudar BusinessLocation na nota, o aprovador e re-resolvido automaticamente
- [ ] CA-2.3.5: Ao mudar o Value da nota (se BusinessLocation ja estiver preenchido), o aprovador e re-resolvido
- [ ] CA-2.3.6: Admin pode gerenciar registros DOA via DOA_Overview

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E2-08 | `TEST_MasterData_DOAResolve_ValidApprover` | Retorna aprovador correto para BusinessLocation + Value dentro da faixa | AAA |
| UT-E2-09 | `TEST_MasterData_DOAResolve_ValueAboveRange` | Retorna vazio quando Value excede todas as faixas | AAA |
| UT-E2-10 | `TEST_MasterData_DOAResolve_NoLocation` | Retorna vazio quando BusinessLocation sem DOA cadastrado | AAA |
| UT-E2-11 | `TEST_MasterData_DOAResolve_InactiveDOA` | DOA com IsActive=false e ignorado | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-2.3.1 | Resolucao com valor na faixa | DOA: Curitiba, 0-50k, Joao | Selecionar BusinessLocation="Curitiba", Value=30000 | Aprovador = "Joao Gestor" |
| CT-2.3.2 | Resolucao com valor acima da faixa | DOA: Curitiba, max 200k | Selecionar BusinessLocation="Curitiba", Value=500000 | Aprovador vazio, mensagem informativa |
| CT-2.3.3 | Local sem DOA cadastrado | Sem DOA para "Belo Horizonte" | Selecionar BusinessLocation="Belo Horizonte" | Aprovador vazio, mensagem informativa |
| CT-2.3.4 | Troca de BusinessLocation | Nota com Aprovador "Joao" (Curitiba) | Trocar para "Sete Lagoas" | Aprovador muda para "Carlos Gestor" |
| CT-2.3.5 | DOA inativo ignorado | DOA Curitiba 0-50k com IsActive=false | Selecionar Curitiba, Value=30000 | Aprovador vazio (DOA inativo ignorado) |

---

## Item 2.4 — Intercompany Auto-Fill

> **Objetivo:** Quando a PartnerCompany selecionada for intercompany (`IsIntercompany = true`), preencher automaticamente as contas contabeis associadas.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Nanoflow | `NFO_Note_OnChangePartnerCompany` | TN_Core | On Change: verifica `IsIntercompany`, se true preenche contas automaticamente |
| Associacao | `PC_ClientAccount` | TN_MasterData | PartnerCompany → Account (tipo Cliente) |
| Associacao | `PC_SupplierAccount` | TN_MasterData | PartnerCompany → Account (tipo Fornecedor) |

### Fluxo de Auto-Preenchimento

```mermaid
flowchart TD
    START([Criador seleciona<br/>PartnerCompany]) --> NFO["NFO_Note_OnChangePartnerCompany"]

    NFO --> CHECK{IsIntercompany = true?}

    CHECK -->|Sim| FILL["Auto-preenche:<br/>Note_ClientAccount ← PC_ClientAccount<br/>Note_SupplierAccount ← PC_SupplierAccount"]
    CHECK -->|Nao| CLEAR["Limpa campos de contas<br/>(se estavam preenchidos)"]

    FILL --> LOCK["Campos de contas ficam<br/>somente-leitura (Conditional Visibility)"]
    CLEAR --> UNLOCK["Campos de contas ficam<br/>editaveis"]

    LOCK --> END_OK([Contas preenchidas automaticamente])
    UNLOCK --> END_MANUAL([Criador preenche manualmente])

    style START fill:#4CAF50,color:#fff
    style CHECK fill:#FF9800,color:#fff
    style FILL fill:#2196F3,color:#fff
    style CLEAR fill:#9E9E9E,color:#fff
    style LOCK fill:#9C27B0,color:#fff
    style UNLOCK fill:#607D8B,color:#fff
```

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Implementar `NFO_Note_OnChangePartnerCompany` com verificacao de IsIntercompany | Nanoflow | M |
| 2 | Configurar auto-preenchimento de Note_ClientAccount e Note_SupplierAccount | Nanoflow | P |
| 3 | Configurar Conditional Visibility: campos somente-leitura quando intercompany | Page Config | M |
| 4 | Tratar cenario de troca de PartnerCompany (limpar e re-preencher) | Nanoflow | P |
| 5 | Validar que contas associadas a PartnerCompany existem e estao ativas | Nanoflow | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **5** |
| Business Impact (BI) | **5** |
| UI Complexity | **7** |
| ROE (BI / Energy) | **1.00** |

### Criterios de Aceitacao

- [ ] CA-2.4.1: Ao selecionar PartnerCompany com `IsIntercompany = true`, campos ClientAccount e SupplierAccount sao preenchidos automaticamente
- [ ] CA-2.4.2: Campos de contas ficam somente-leitura quando preenchidos automaticamente (intercompany)
- [ ] CA-2.4.3: Ao selecionar PartnerCompany com `IsIntercompany = false`, campos de contas ficam editaveis e vazios
- [ ] CA-2.4.4: Ao trocar de PartnerCompany intercompany para nao-intercompany, campos sao limpos e ficam editaveis
- [ ] CA-2.4.5: Se a PartnerCompany nao tiver contas associadas, os campos permanecem vazios mesmo com intercompany

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E2-12 | `TEST_MasterData_IntercompanyAutoFill` | Intercompany preenche ClientAccount e SupplierAccount a partir da PartnerCompany | AAA |
| UT-E2-13 | `TEST_MasterData_NonIntercompanyNoFill` | Nao-intercompany nao preenche contas automaticamente | AAA |
| UT-E2-14 | `TEST_MasterData_IntercompanySwitch_ClearsAccounts` | Trocar de intercompany para nao-intercompany limpa contas | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-2.4.1 | Selecionar empresa intercompany | PC "CNH Industrial" com IsIntercompany=true e contas associadas | Selecionar "CNH Industrial" como PartnerCompany | ClientAccount e SupplierAccount preenchidos, campos somente-leitura |
| CT-2.4.2 | Selecionar empresa nao-intercompany | PC "External Corp" com IsIntercompany=false | Selecionar "External Corp" como PartnerCompany | Campos de contas vazios e editaveis |
| CT-2.4.3 | Trocar de intercompany para nao | Nota com PC intercompany selecionada | Trocar para PC nao-intercompany | Contas limpas, campos editaveis |
| CT-2.4.4 | Intercompany sem contas associadas | PC intercompany sem contas vinculadas | Selecionar PC intercompany sem contas | Campos de contas vazios, sem erro |

---

## Resumo de Metricas — E2

```mermaid
pie title Distribuicao de Energy — E2
    "2.1 CRUD (13)" : 13
    "2.2 Autocomplete (8)" : 8
    "2.3 DOA (8)" : 8
    "2.4 Intercompany (5)" : 5
```

| Item | Energy | BI | UI | ROE |
|---|---|---|---|---|
| 2.1 — CRUD Referencia | 13 | 8 | 5 | 0.62 |
| 2.2 — Dealers Autocomplete | 8 | 8 | 8 | 1.00 |
| 2.3 — DOA | 8 | 9 | 7 | 1.13 |
| 2.4 — Intercompany | 5 | 5 | 7 | 1.00 |
| **Total E2** | **34** | **7.5** (media) | **6.8** (media) | **0.94** (media) |

---

[← Anterior: E1](E1-identidade-acesso.md) | [Proximo: E3 →](E3-gestao-notas.md)
