<div align="center">

# Entregavel 1 — Identidade e Acesso

### TradeNotes — Autenticacao, RBAC e Perfil do Usuario

[![Modulos](https://img.shields.io/badge/Modulos-TN__Identity_|_TN__Commons-4CAF50?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S1-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-3-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-13-orange?style=flat-square)]()

</div>

---

[← Voltar ao Mapa](../05-mapa-entregaveis.md) | [Proximo: E2 →](E2-dados-mestres.md)

---

## Visao Geral

O Entregavel 1 estabelece a **base de seguranca** da aplicacao TradeNotes, implementando autenticacao customizada, controle de acesso baseado em papeis (RBAC) e exibicao do perfil do usuario na interface. Todos os demais entregaveis dependem desta camada.

| Metrica | Valor |
|---|---|
| Items de Backlog | **3** |
| Energy Total | **13** |
| BI Medio | **7.0** |
| UI Medio | **6.7** |
| Sprint | **S1** |

---

## Fluxo de Login

```mermaid
sequenceDiagram
    actor U as Usuario
    participant LP as Login_Custom<br/>(Page)
    participant NF as NFO_Login_ValidateFields<br/>(Nanoflow)
    participant ACT as ACT_Login_ShowHome<br/>(Microflow)
    participant DB as Database<br/>(UserProfile)
    participant HP as Home_Dashboard<br/>(Page)

    U->>LP: Acessa /login
    LP->>LP: Layout_Login renderiza formulario
    U->>LP: Preenche credenciais
    LP->>NF: On Click → Validacao client-side
    alt Campos vazios
        NF-->>LP: Validation Feedback (erro)
    else Campos preenchidos
        NF->>ACT: Chama sign-in action
        ACT->>DB: Mendix Authentication
        alt Credenciais invalidas
            DB-->>ACT: Falha
            ACT-->>LP: Mensagem de erro
        else Usuario inativo (IsActive = false)
            DB-->>ACT: UserProfile.IsActive = false
            ACT-->>LP: "Conta desativada"
        else Sucesso
            DB-->>ACT: UserProfile autenticado
            ACT->>HP: Redireciona para Home
            HP->>HP: Layout_Main + SNP_Common_Navbar
        end
    end
```

---

## Estrutura RBAC

```mermaid
graph TD
    subgraph "App Security (Production)"
        AS[Mendix App Security<br/>Nivel: Production]
    end

    subgraph "User Roles"
        UR1[Criador]
        UR2[Aprovador]
        UR3[Analista]
        UR4[Admin]
    end

    subgraph "Module Roles — TN_Identity"
        MR1[Identity.User]
        MR2[Identity.Admin]
    end

    subgraph "Module Roles — TN_Commons"
        MR3[Commons.User]
    end

    subgraph "Entity Access — UserProfile"
        EA1["Criador: Read proprio<br/>XPath: [id = '[%CurrentUser%]']"]
        EA2["Admin: Full CRUD<br/>XPath: sem restricao"]
    end

    AS --> UR1 & UR2 & UR3 & UR4
    UR1 -->|mapeia| MR1
    UR2 -->|mapeia| MR1
    UR3 -->|mapeia| MR1
    UR4 -->|mapeia| MR2

    UR1 -->|mapeia| MR3
    UR2 -->|mapeia| MR3
    UR3 -->|mapeia| MR3
    UR4 -->|mapeia| MR3

    MR1 --> EA1
    MR2 --> EA2

    style AS fill:#1a365d,color:#fff
    style UR1 fill:#4CAF50,color:#fff
    style UR2 fill:#FF9800,color:#fff
    style UR3 fill:#9C27B0,color:#fff
    style UR4 fill:#607D8B,color:#fff
    style MR1 fill:#81C784,color:#fff
    style MR2 fill:#78909C,color:#fff
    style MR3 fill:#9E9E9E,color:#fff
```

---

## Modelo de Dominio — TN_Identity

```mermaid
erDiagram
    UserProfile ||--|| SystemUser : "generalizacao"
    UserProfile }o--|| BusinessLocation : "UP_BusinessLocation"

    UserProfile {
        String Department
        String Division
        String CNPJ
        String Phone
        Boolean IsActive
    }

    SystemUser {
        String Name
        String FullName
        String Email
        String Password
    }

    BusinessLocation {
        String Name
        String Code
        Boolean IsActive
    }
```

---

## Item 1.1 — Autenticacao (Login / Logout)

> **Objetivo:** Implementar login customizado com validacao de campos e verificacao de status ativo do usuario.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Entidade | `UserProfile` (gen. `System.User`) | TN_Identity | Extensao do usuario com Department, Division, CNPJ, Phone, IsActive |
| Pagina | `Login_Custom` | TN_Identity | Tela de login com campos Username e Password |
| Layout | `Layout_Login` | TN_Commons | Layout sem navegacao, centrado, para tela de login |
| Layout | `Layout_Main` | TN_Commons | Layout principal com sidebar e Navbar |
| Snippet | `SNP_Common_Navbar` | TN_Commons | Barra de navegacao com logo, menu e perfil do usuario |
| Microflow | `ACT_Login_ShowHome` | TN_Identity | Autentica usuario, verifica IsActive, redireciona para Home |
| Nanoflow | `NFO_Login_ValidateFields` | TN_Identity | Validacao client-side de campos obrigatorios |

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Criar entidade `UserProfile` com generalizacao `System.User` | Domain Model | P |
| 2 | Adicionar atributos Department, Division, CNPJ, Phone, IsActive | Domain Model | P |
| 3 | Criar `Layout_Login` sem navegacao | Layout | P |
| 4 | Criar `Layout_Main` com sidebar e Navbar | Layout | M |
| 5 | Criar pagina `Login_Custom` com formulario | Page | M |
| 6 | Implementar `NFO_Login_ValidateFields` | Nanoflow | P |
| 7 | Implementar `ACT_Login_ShowHome` com validacao de IsActive | Microflow | M |
| 8 | Configurar `SNP_Common_Navbar` com menu e branding | Snippet | M |
| 9 | Configurar Navigation para Login_Custom como pagina padrao | App Settings | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **5** |
| Business Impact (BI) | **9** |
| UI Complexity | **8** |
| ROE (BI / Energy) | **1.80** |

### Criterios de Aceitacao

- [ ] CA-1.1.1: Usuario com credenciais validas e `IsActive = true` consegue autenticar e e redirecionado para a Home
- [ ] CA-1.1.2: Usuario com credenciais invalidas ve mensagem de erro adequada
- [ ] CA-1.1.3: Usuario com `IsActive = false` e impedido de logar e recebe mensagem "Conta desativada"
- [ ] CA-1.1.4: Campos vazios exibem validacao client-side via Nanoflow antes de enviar ao servidor
- [ ] CA-1.1.5: Apos login, `Layout_Main` e `SNP_Common_Navbar` sao exibidos corretamente
- [ ] CA-1.1.6: Logout retorna para `Login_Custom`

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E1-01 | `TEST_Identity_UserProfileCreation` | UserProfile criado com todos os atributos obrigatorios populados | AAA |
| UT-E1-02 | `TEST_Identity_InactiveUserBlock` | Usuario com IsActive=false e bloqueado no fluxo de autenticacao | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-1.1.1 | Login com credenciais validas | Usuario ativo cadastrado | Inserir username/password corretos e clicar Login | Redirecionado para Home com Navbar visivel |
| CT-1.1.2 | Login com senha incorreta | Usuario ativo cadastrado | Inserir username correto e password errado | Mensagem "Credenciais invalidas" exibida |
| CT-1.1.3 | Login com usuario inativo | Usuario com IsActive=false | Inserir credenciais corretas | Mensagem "Conta desativada" exibida |
| CT-1.1.4 | Login com campos vazios | Pagina de login aberta | Clicar Login sem preencher campos | Validacao client-side exibe erros nos campos |
| CT-1.1.5 | Logout | Usuario autenticado | Clicar no botao de logout | Redirecionado para Login_Custom, sessao encerrada |

---

## Item 1.2 — Autorizacao RBAC

> **Objetivo:** Configurar 4 User Roles com Module Roles, Entity Access e XPath constraints para controle de acesso granular.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| User Role | `Criador` | App Security | Cria e gerencia suas proprias notas |
| User Role | `Aprovador` | App Security | Aprova notas conforme DOA |
| User Role | `Analista` | App Security | Analisa, registra SAP, gera PDF — NAO pode criar notas (RN-02) |
| User Role | `Admin` | App Security | Acesso total a plataforma |
| Module Role | `Identity.User` | TN_Identity | Acesso basico de usuario |
| Module Role | `Identity.Admin` | TN_Identity | Administracao de usuarios |
| Module Role | `Commons.User` | TN_Commons | Acesso a layouts, snippets e enumeracoes |
| Entity Access | XPath `UserProfile` — Creator | TN_Identity | `[id = '[%CurrentUser%]']` — le apenas seu perfil |
| Entity Access | XPath `UserProfile` — Admin | TN_Identity | Sem restricao — CRUD completo |

### Mapeamento User Roles → Module Roles

| User Role | TN_Identity | TN_Commons | TN_Core | TN_MasterData | TN_Workflow | TN_Documents | TN_Notifications | TN_Dashboard |
|---|---|---|---|---|---|---|---|---|
| Criador | User | User | Creator | Reader | — | — | User | User |
| Aprovador | User | User | Approver | Reader | Approver | — | User | User |
| Analista | User | User | Analyst | Reader | Analyst | Generator | User | FullAccess |
| Admin | Admin | User | Admin | Admin | Admin | Admin | Admin | Admin |

### Regra de Negocio RN-02

> **Analista NAO pode criar notas** — Enforcement: Entity Access Rule `TN_Core.Note` para Module Role `Core.Analyst` sem permissao de **Create**.

```mermaid
graph LR
    subgraph "Entity Access — Note"
        direction TB
        CR["Creator<br/>✅ Create | ✅ Read (XPath) | ✅ Write (XPath)"]
        AP["Approver<br/>❌ Create | ✅ Read (XPath) | ✅ Write (XPath)"]
        AN["Analyst<br/>❌ Create | ✅ Read (All) | ✅ Write (subset)"]
        AD["Admin<br/>✅ Create | ✅ Read (All) | ✅ Write (All) | ✅ Delete"]
    end

    style CR fill:#4CAF50,color:#fff
    style AP fill:#FF9800,color:#fff
    style AN fill:#9C27B0,color:#fff
    style AD fill:#607D8B,color:#fff
```

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Configurar App Security para nivel `Production` | App Security | P |
| 2 | Criar 4 User Roles (Criador, Aprovador, Analista, Admin) | App Security | P |
| 3 | Criar Module Roles em cada modulo | Module Security | M |
| 4 | Mapear User Roles para Module Roles | App Security | M |
| 5 | Configurar Entity Access Rules com XPath constraints | Entity Access | G |
| 6 | Configurar Page Access por User Role | Page Access | M |
| 7 | Configurar Microflow Access por Module Role | Microflow Access | M |
| 8 | Validar RN-02: Analyst sem Create em Note | Entity Access | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **5** |
| Business Impact (BI) | **9** |
| UI Complexity | **7** |
| ROE (BI / Energy) | **1.80** |

### Criterios de Aceitacao

- [ ] CA-1.2.1: 4 User Roles configurados no App Security (Criador, Aprovador, Analista, Admin)
- [ ] CA-1.2.2: Cada User Role mapeia corretamente para os Module Roles descritos na tabela
- [ ] CA-1.2.3: Entity Access com XPath garante que Criador ve apenas seus dados
- [ ] CA-1.2.4: Analista NAO consegue criar notas (RN-02) — tentativa retorna erro de seguranca
- [ ] CA-1.2.5: Admin tem CRUD completo em todas as entidades
- [ ] CA-1.2.6: Page Access restringe paginas conforme o role (ex: Admin Overview nao acessivel por Criador)

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E1-03 | `TEST_Security_CreatorCannotSeeOtherNotes` | Criador com XPath retorna apenas suas notas | AAA |
| UT-E1-04 | `TEST_Security_AnalystSeesAllNotes` | Analista sem restricao XPath em Note ve todas | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-1.2.1 | Criador acessa apenas suas notas | Criador logado com notas proprias e de outros | Acessar lista de notas | Apenas notas criadas pelo usuario sao exibidas |
| CT-1.2.2 | Analista ve todas as notas | Analista logado com notas de diferentes criadores | Acessar lista de notas | Todas as notas sao exibidas |
| CT-1.2.3 | Analista tenta criar nota | Analista logado | Tentar acessar pagina de criacao de nota | Acesso negado / pagina nao disponivel na navegacao |
| CT-1.2.4 | Admin acessa overview de usuarios | Admin logado | Navegar para Admin > Usuarios | Pagina exibida com CRUD completo |
| CT-1.2.5 | Criador tenta acessar Admin | Criador logado | Tentar acessar URL de administracao | Acesso negado (Page Access) |

---

## Item 1.3 — Perfil na Interface

> **Objetivo:** Exibir dados do perfil do usuario logado na Navbar e pre-preencher dados do criador em formularios.

### Artefatos Mendix

| Tipo | Nome | Modulo | Descricao |
|---|---|---|---|
| Snippet | `SNP_Common_Navbar` | TN_Commons | Exibe `$currentUser/FullName` e avatar no canto superior direito |
| Microflow | `DS_Identity_GetCurrentProfile` | TN_Identity | Data Source que retorna o UserProfile do usuario logado |
| Nanoflow | `NFO_Note_PreFillCreatorData` | TN_Core | Pre-preenche Department, Division e BusinessLocation do criador ao abrir formulario de nova nota |

### Fluxo de Exibicao do Perfil

```mermaid
graph LR
    A[Usuario Autenticado] --> B[Layout_Main carrega]
    B --> C[SNP_Common_Navbar]
    C --> D["DS_Identity_GetCurrentProfile<br/>(Data Source)"]
    D --> E["Exibe FullName + Department"]

    B --> F[Pagina Note_Create]
    F --> G["NFO_Note_PreFillCreatorData<br/>(Nanoflow)"]
    G --> H["Pre-preenche Department,<br/>Division, BusinessLocation"]

    style C fill:#9E9E9E,color:#fff
    style D fill:#4CAF50,color:#fff
    style G fill:#2196F3,color:#fff
```

### Atividades

| # | Atividade | Tipo | Estimativa |
|---|---|---|---|
| 1 | Implementar `DS_Identity_GetCurrentProfile` retornando UserProfile do `[%CurrentUser%]` | Microflow | P |
| 2 | Configurar `SNP_Common_Navbar` com Data View usando DS | Snippet | P |
| 3 | Exibir `FullName` e `Department` na Navbar | Widget Config | P |
| 4 | Implementar `NFO_Note_PreFillCreatorData` | Nanoflow | M |
| 5 | Integrar NFO na pagina Note_Create (on-open trigger) | Page Config | P |

### Metricas

| Metrica | Valor |
|---|---|
| Energy | **3** |
| Business Impact (BI) | **3** |
| UI Complexity | **5** |
| ROE (BI / Energy) | **1.00** |

### Criterios de Aceitacao

- [ ] CA-1.3.1: Navbar exibe o nome completo (`FullName`) do usuario logado
- [ ] CA-1.3.2: `DS_Identity_GetCurrentProfile` retorna o UserProfile correto para o usuario autenticado
- [ ] CA-1.3.3: Ao abrir formulario de criacao de nota, Department e Division sao pre-preenchidos a partir do perfil do criador
- [ ] CA-1.3.4: Se o usuario nao tiver BusinessLocation vinculado, o campo permanece vazio sem erro

### Testes Unitarios

| ID | Microflow de Teste | O que Valida | Padrao |
|---|---|---|---|
| UT-E1-05 | `TEST_Identity_GetCurrentProfile_ReturnsUser` | DS retorna UserProfile do usuario logado com atributos corretos | AAA |
| UT-E1-06 | `TEST_Identity_PreFillCreatorData_PopulatesFields` | NFO preenche Department e Division corretamente | AAA |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-1.3.1 | Nome exibido na Navbar | Usuario logado com FullName "Maria Silva" | Observar Navbar | "Maria Silva" exibido no canto superior direito |
| CT-1.3.2 | Pre-preenchimento ao criar nota | Criador logado com Department="Finance" | Abrir formulario de nova nota | Campo Department pre-preenchido com "Finance" |
| CT-1.3.3 | Usuario sem BusinessLocation | Criador sem BusinessLocation vinculado | Abrir formulario de nova nota | Campo BusinessLocation vazio, sem erros |

---

## Resumo de Metricas — E1

```mermaid
pie title Distribuicao de Energy — E1
    "1.1 Autenticacao (5)" : 5
    "1.2 RBAC (5)" : 5
    "1.3 Perfil (3)" : 3
```

| Item | Energy | BI | UI | ROE |
|---|---|---|---|---|
| 1.1 — Autenticacao | 5 | 9 | 8 | 1.80 |
| 1.2 — RBAC | 5 | 9 | 7 | 1.80 |
| 1.3 — Perfil | 3 | 3 | 5 | 1.00 |
| **Total E1** | **13** | **7.0** (media) | **6.7** (media) | **1.53** (media) |

---

[← Voltar ao Mapa](../05-mapa-entregaveis.md) | [Proximo: E2 →](E2-dados-mestres.md)
