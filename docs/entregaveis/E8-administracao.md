<div align="center">

# Entregavel 8 — Administracao

### TradeNotes — Painel Admin, Gestao de Usuarios e DOA

[![Modulo](https://img.shields.io/badge/Modulo-TN__Admin-795548?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S5--S6-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-3-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-26-orange?style=flat-square)]()

</div>

---

[← Anterior: E7 — Dashboard e Relatorios](E7-dashboard.md) | [Voltar ao README →](../../README.md)

---

## Resumo

Este entregavel implementa o **painel de administracao** completo do TradeNotes, permitindo ao usuario Admin gerenciar todos os dados mestres, usuarios e regras de DOA (Delegation of Authority) em uma interface unificada. A pagina `Admin_Overview` utiliza um **Tab Container** com 9 abas — uma para cada entidade administravel — cada uma com um **Data Grid 2** e paginas **Pop-Up** de edicao. Inclui tambem gestao completa de usuarios e configuracao da tabela DOA com aprovadores filtrados por local de negocio.

---

## Indice de Items

| # | Item de Backlog | Energy | Prioridade |
|---|---|---|---|
| 8.1 | [Painel Admin](#81-painel-admin) | 13 | Media |
| 8.2 | [Gestao de Usuarios](#82-gestao-de-usuarios) | 8 | Media |
| 8.3 | [Gestao DOA](#83-gestao-doa) | 5 | Media |
| | **Total** | **26** | |

---

## 8.1 Painel Admin

**Energy:** 13 | **Modulo:** TN_Admin

### Descricao

Implementar a pagina `Admin_Overview` com um **Tab Container** contendo 9 abas para gerenciamento de todas as entidades de dados mestres e configuracoes do sistema. Cada aba contem um **Data Grid 2** com funcionalidades de busca, ordenacao e paginacao, alem de botoes para criar, editar e desativar registros via paginas **Pop-Up**.

### Estrutura do Painel Admin

```mermaid
graph TD
    subgraph ADMIN["Admin_Overview — Tab Container"]
        direction TB

        subgraph TABS["9 Abas"]
            direction LR
            T1["1. Countries"]
            T2["2. Currencies"]
            T3["3. Partner<br/>Companies"]
            T4["4. Business<br/>Locations"]
            T5["5. Dealer<br/>Suppliers"]
            T6["6. Accounts"]
            T7["7. Profit/Cost<br/>Centers"]
            T8["8. Users"]
            T9["9. DOA"]
        end

        subgraph CONTENT["Conteudo de cada Aba"]
            DG["Data Grid 2<br/>Search Bar + Sort + Pagination"]
            DG --> BTN_NEW["Botao: Novo"]
            DG --> BTN_EDIT["Botao: Editar"]
            DG --> BTN_DEACT["Botao: Desativar"]
            BTN_NEW --> POPUP["Pop-Up Page<br/>(Create/Edit Form)"]
            BTN_EDIT --> POPUP
        end
    end

    T1 --> CONTENT
    T2 --> CONTENT
    T3 --> CONTENT
    T4 --> CONTENT
    T5 --> CONTENT
    T6 --> CONTENT
    T7 --> CONTENT
    T8 --> CONTENT
    T9 --> CONTENT

    style ADMIN fill:#795548,color:#fff
    style TABS fill:#1a365d,color:#fff
    style CONTENT fill:#2196F3,color:#fff
    style DG fill:#4CAF50,color:#fff
    style POPUP fill:#FF9800,color:#fff
```

### Detalhamento das Abas

| # | Aba | Entidade | Modulo Fonte | Colunas Principais | Acoes |
|---|---|---|---|---|---|
| 1 | Countries | `Country` | TN_MasterData | Name, Code, IsActive | Criar, Editar, Desativar |
| 2 | Currencies | `Currency` | TN_MasterData | Name, Code, Symbol | Criar, Editar |
| 3 | Partner Companies | `PartnerCompany` | TN_MasterData | Name, ClientAccount, SupplierAccount | Criar, Editar |
| 4 | Business Locations | `BusinessLocation` | TN_MasterData | Name, Code, Country | Criar, Editar, Desativar |
| 5 | Dealer/Suppliers | `DealerSupplier` | TN_MasterData | Name, Type, SAPCode, ECommerceCode, Country | Criar, Editar, Desativar |
| 6 | Accounts | `Account` | TN_MasterData | Code, Name, AccountType | Criar, Editar |
| 7 | Profit/Cost Centers | `ProfitCenter`, `CostCenter` | TN_MasterData | Code, Name | Criar, Editar |
| 8 | Users | `UserProfile` | TN_Identity | Name, Email, Role, Department, IsActive | Ver Item 8.2 |
| 9 | DOA | `DOA` | TN_MasterData | Approver, Location, MinValue, MaxValue, IsActive | Ver Item 8.3 |

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Page | `Admin_Overview` | Pagina principal com Tab Container de 9 abas |
| Page | `Admin_Country_Edit` | Pop-Up para criar/editar Country |
| Page | `Admin_Currency_Edit` | Pop-Up para criar/editar Currency |
| Page | `Admin_PartnerCompany_Edit` | Pop-Up para criar/editar PartnerCompany |
| Page | `Admin_BusinessLocation_Edit` | Pop-Up para criar/editar BusinessLocation |
| Page | `Admin_DealerSupplier_Edit` | Pop-Up para criar/editar DealerSupplier |
| Page | `Admin_Account_Edit` | Pop-Up para criar/editar Account |
| Page | `Admin_ProfitCenter_Edit` | Pop-Up para criar/editar ProfitCenter |
| Page | `Admin_CostCenter_Edit` | Pop-Up para criar/editar CostCenter |
| Microflow | `ACT_Admin_SaveEntity` | Generico: Commit + Close Page |
| Microflow | `ACT_Admin_Deactivate` | Change IsActive = false + Commit |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar pagina `Admin_Overview` | Layout com Tab Container de 9 abas |
| A2 | Configurar Data Grid 2 por aba | Search bar, colunas, sort, paginacao |
| A3 | Criar paginas Pop-Up de edicao | 9 paginas de formulario (Create/Edit) |
| A4 | Implementar `ACT_Admin_SaveEntity` | Commit + Close Page + Refresh Grid |
| A5 | Implementar `ACT_Admin_Deactivate` | Soft delete (IsActive = false) |
| A6 | Configurar Page Access | Apenas role Admin acessa Admin_Overview |
| A7 | Adicionar menu de navegacao | Item "Administracao" visivel apenas para Admin |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Pagina Admin_Overview contem 9 abas funcionais |
| CA-02 | Cada aba exibe Data Grid 2 com busca, sort e paginacao |
| CA-03 | Botao "Novo" abre Pop-Up de criacao |
| CA-04 | Botao "Editar" abre Pop-Up com dados preenchidos |
| CA-05 | Botao "Desativar" altera IsActive para false (soft delete) |
| CA-06 | Apenas usuarios com role Admin acessam a pagina |
| CA-07 | Grid atualiza automaticamente apos salvar/desativar |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Acesso como Admin | Login como Admin | Navegar para Administracao | Pagina Admin_Overview carrega com 9 abas |
| CT-02 | Acesso negado para Criador | Login como Criador | Tentar acessar /admin | Pagina nao acessivel (403) |
| CT-03 | Criar Country | Aba Countries aberta | Clicar "Novo", preencher Name e Code | Country criado e visivel no grid |
| CT-04 | Editar DealerSupplier | DealerSupplier existente | Clicar "Editar", alterar Name | Name atualizado no grid |
| CT-05 | Desativar BusinessLocation | BusinessLocation ativo | Clicar "Desativar" | IsActive = false, registro nao aparece para Criadores |

---

## 8.2 Gestao de Usuarios

**Energy:** 8 | **Modulo:** TN_Admin

### Descricao

Implementar a aba "Users" do painel admin com funcionalidades completas de gestao de usuarios: criacao de novos usuarios com atribuicao de role, desativacao de contas e reset de senha. Utiliza `Data Grid 2` com filtros por role, departamento e status.

### Fluxo de Gestao de Usuarios

```mermaid
flowchart TD
    ADMIN([Admin abre aba Users]) --> GRID["Data Grid 2<br/>Lista de UserProfiles<br/>Filtros: Role, Department, IsActive"]

    GRID --> NEW["ACT_User_Create"]
    GRID --> DEACT["ACT_User_Deactivate"]
    GRID --> RESET["ACT_User_ResetPassword"]

    NEW --> FORM["Admin_User_Create<br/>(Pop-Up Page)"]
    FORM --> FILL["Preencher:<br/>Name, Email, Department,<br/>Division, CNPJ, Role"]
    FILL --> ASSIGN["Atribuir User Role<br/>(Criador/Aprovador/Analista/Admin)"]
    ASSIGN --> SAVE["Commit UserProfile<br/>+ System.User"]
    SAVE --> EMAIL["SUB_Email_SendWelcome<br/>(credenciais temporarias)"]

    DEACT --> CONFIRM{Confirmar<br/>desativacao?}
    CONFIRM -->|Sim| DISABLE["Change: IsActive = false<br/>+ Block Login"]
    CONFIRM -->|Nao| GRID

    RESET --> CONFIRM2{Confirmar<br/>reset?}
    CONFIRM2 -->|Sim| NEWPASS["Gerar senha temporaria<br/>+ SUB_Email_SendPasswordReset"]
    CONFIRM2 -->|Nao| GRID

    style ADMIN fill:#795548,color:#fff
    style GRID fill:#4CAF50,color:#fff
    style FORM fill:#FF9800,color:#fff
    style SAVE fill:#2196F3,color:#fff
    style EMAIL fill:#00BCD4,color:#fff
    style DISABLE fill:#F44336,color:#fff
```

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Page | `Admin_User_Create` | Pop-Up de criacao de usuario |
| Page | `Admin_User_Edit` | Pop-Up de edicao de usuario |
| Microflow | `ACT_User_Create` | Cria UserProfile + System.User + atribui role |
| Microflow | `ACT_User_Deactivate` | Desativa usuario (IsActive = false, bloqueia login) |
| Microflow | `ACT_User_ResetPassword` | Gera senha temporaria e envia por e-mail |
| Microflow | `SUB_Email_SendWelcome` | E-mail de boas-vindas com credenciais |
| Microflow | `SUB_Email_SendPasswordReset` | E-mail com nova senha temporaria |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar pagina `Admin_User_Create` | Formulario com campos de UserProfile + selecao de Role |
| A2 | Implementar `ACT_User_Create` | Create System.User + UserProfile + Role assignment |
| A3 | Implementar `ACT_User_Deactivate` | Change IsActive + Block System.User |
| A4 | Implementar `ACT_User_ResetPassword` | Generate temp password + send email |
| A5 | Configurar Data Grid 2 na aba Users | Colunas: Name, Email, Role, Department, Division, IsActive |
| A6 | Adicionar filtros ao Data Grid 2 | Drop-down filter: Role, Text filter: Department, Toggle: IsActive |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Admin pode criar novo usuario com role atribuido |
| CA-02 | Novo usuario recebe e-mail de boas-vindas com credenciais temporarias |
| CA-03 | Admin pode desativar usuario (soft delete, nao exclui dados) |
| CA-04 | Usuario desativado nao consegue fazer login |
| CA-05 | Admin pode resetar senha de qualquer usuario |
| CA-06 | Filtros de role, departamento e status funcionam no grid |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Criar usuario Criador | Admin logado, aba Users | Clicar "Novo", preencher dados, role = Criador | Usuario criado, e-mail enviado |
| CT-02 | Desativar usuario | Usuario ativo existente | Clicar "Desativar", confirmar | IsActive = false, login bloqueado |
| CT-03 | Reset de senha | Usuario ativo existente | Clicar "Reset Senha", confirmar | Nova senha enviada por e-mail |
| CT-04 | Filtrar por role | Usuarios com roles diversos | Selecionar "Aprovador" no filtro | Grid mostra apenas Aprovadores |
| CT-05 | Tentar desativar a si mesmo | Admin logado | Clicar "Desativar" no proprio registro | Bloqueado: "Nao e possivel desativar seu proprio usuario" |

---

## 8.3 Gestao DOA

**Energy:** 5 | **Modulo:** TN_Admin

### Descricao

Implementar a aba "DOA" (Delegation of Authority) do painel admin com gestao das faixas de aprovacao. Cada registro DOA vincula um **aprovador** a um **local de negocio** com faixa de valor (MinValue/MaxValue). O Combo Box de aprovadores e **filtrado** para exibir apenas usuarios com role Aprovador, e o Combo Box de local utiliza selecao por BusinessLocation.

### Modelo DOA

```mermaid
erDiagram
    DOA ||--o| UserProfile : "DOA_Approver"
    DOA ||--o| BusinessLocation : "DOA_BusinessLocation"

    DOA {
        Decimal MinValue
        Decimal MaxValue
        Boolean IsActive
    }

    UserProfile {
        String Name
        String Department
        Boolean IsActive
    }

    BusinessLocation {
        String Name
        String Code
    }
```

### Resolucao de Aprovador via DOA

```mermaid
flowchart TD
    START([Nota submetida]) --> SUB["SUB_DOA_ResolveApprover<br/>($Note)"]
    SUB --> GET["Retrieve: BusinessLocation<br/>da Note"]
    GET --> FIND["Retrieve: DOA<br/>WHERE Location = $Location<br/>AND MinValue <= $Note/Value<br/>AND MaxValue >= $Note/Value<br/>AND IsActive = true"]
    FIND --> CHECK{DOA encontrado?}
    CHECK -->|Sim| RETURN["Return: DOA_Approver<br/>(UserProfile)"]
    CHECK -->|Nao| ERROR["Validation Feedback:<br/>Nenhum aprovador configurado<br/>para este local e valor"]

    style START fill:#795548,color:#fff
    style SUB fill:#9C27B0,color:#fff
    style FIND fill:#2196F3,color:#fff
    style RETURN fill:#4CAF50,color:#fff
    style ERROR fill:#F44336,color:#fff
```

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Page | `Admin_DOA_Edit` | Pop-Up para criar/editar registro DOA |
| Microflow | `ACT_DOA_Save` | Valida faixas e salva registro DOA |
| Microflow | `VAL_DOA_NoOverlap` | Valida que faixas nao se sobrepoem para mesmo local |
| Microflow | `DS_DOA_ApproverFilter` | Data source filtrado: apenas usuarios com role Aprovador |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Configurar aba DOA no Tab Container | Data Grid 2 com registros DOA |
| A2 | Criar pagina `Admin_DOA_Edit` | Combo Box filtrado para Approver e BusinessLocation |
| A3 | Implementar `DS_DOA_ApproverFilter` | Retrieve UserProfile WHERE Role = Aprovador AND IsActive = true |
| A4 | Implementar `VAL_DOA_NoOverlap` | Verificar sobreposicao de faixas para mesmo BusinessLocation |
| A5 | Implementar `ACT_DOA_Save` | Validacao + Commit + Close Page |
| A6 | Configurar colunas do Data Grid 2 | Approver Name, Location Name, MinValue, MaxValue, IsActive |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Combo Box de aprovadores exibe apenas usuarios com role Aprovador |
| CA-02 | Combo Box de local exibe BusinessLocations ativas |
| CA-03 | Sistema impede faixas de valor sobrepostas para o mesmo local |
| CA-04 | MinValue deve ser menor que MaxValue |
| CA-05 | Registros DOA podem ser desativados sem exclusao |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Criar DOA valido | Aprovador e Location existentes | Preencher Min=0, Max=50000, selecionar Aprovador e Location | DOA criado e visivel no grid |
| CT-02 | Faixas sobrepostas | DOA existente: 0-50000 para Location A | Criar DOA: 30000-80000 para Location A | Erro: "Faixa de valor sobrepoe registro existente" |
| CT-03 | MinValue > MaxValue | Formulario DOA aberto | Preencher Min=100000, Max=50000 | Erro: "Valor minimo deve ser menor que maximo" |
| CT-04 | Filtro de aprovadores | 3 Aprovadores e 2 Criadores no sistema | Abrir Combo Box de aprovador | Apenas 3 Aprovadores listados |
| CT-05 | Desativar DOA | DOA ativo existente | Clicar "Desativar" | IsActive = false, aprovador nao resolvido para essa faixa |

---

## Dependencias

```mermaid
graph LR
    E1["E1 — Identidade<br/>(UserProfile, Roles)"] --> E8["E8 — Administracao"]
    E2["E2 — Dados Mestres<br/>(Entidades admin)"] --> E8
    E7["E7 — Dashboard<br/>(Navegacao)"] --> E8

    style E1 fill:#4CAF50,color:#fff
    style E2 fill:#2196F3,color:#fff
    style E7 fill:#607D8B,color:#fff
    style E8 fill:#795548,color:#fff
```

| Dependencia | Modulo | Motivo |
|---|---|---|
| E1 — Identidade e Acesso | TN_Identity | UserProfile e roles para gestao de usuarios e DOA |
| E2 — Dados Mestres | TN_MasterData | Entidades administraveis (Country, Currency, DealerSupplier, etc.) |
| E7 — Dashboard | TN_Dashboard | Navegacao e estrutura de menu para acesso ao Admin |

---

[← Anterior: E7 — Dashboard e Relatorios](E7-dashboard.md) | [Voltar ao README →](../../README.md)
