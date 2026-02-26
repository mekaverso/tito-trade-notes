<div align="center">

# Mapa de Entregaveis

### TradeNotes — Roadmap, Dependencias e Visao Geral

[![Entregaveis](https://img.shields.io/badge/Entregaveis-8-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Backlog_Items-26-green?style=flat-square)]()
[![Sprints](https://img.shields.io/badge/Sprints-6-orange?style=flat-square)]()

</div>

---

[← Voltar ao README](../README.md) | [Anterior: Estrategia de Testes](04-estrategia-testes.md) | [Proximo: E1 — Identidade e Acesso →](entregaveis/E1-identidade-acesso.md)

---

## 1. Hierarquia de Entregaveis

```mermaid
graph TD
    E["Entregavel (Epico)"]
    E --> IB["Item de Backlog<br/>(funcionalidade entregavel)"]
    IB --> A1["Artefatos Mendix<br/>Entities, Microflows,<br/>Nanoflows, Pages, Workflows"]
    IB --> A2["Atividades<br/>(tarefas tecnicas)"]
    IB --> A3["Plano de Testes"]
    A3 --> CA["Criterios de Aceitacao"]
    A3 --> UT["Testes Unitarios<br/>(TEST_ microflows)"]
    A3 --> CT["Cenarios de Teste"]
    A3 --> CS["Casos de Teste"]

    style E fill:#1a365d,color:#fff
    style IB fill:#2196F3,color:#fff
    style A1 fill:#4CAF50,color:#fff
    style A3 fill:#FF9800,color:#fff
```

---

## 2. Roadmap de Entregaveis

```mermaid
gantt
    title Roadmap TradeNotes — Sprints
    dateFormat YYYY-MM-DD
    axisFormat %b

    section E1 - Identidade
    Autenticacao e RBAC          :e1, 2026-03-01, 14d

    section E2 - Dados Mestres
    CRUD + DOA + Autocomplete    :e2, 2026-03-01, 28d

    section E3 - Gestao Notas
    Formulario + Listagem        :e3, 2026-03-15, 28d

    section E4 - Workflow
    Aprovacao + Acoes Analista   :e4, 2026-03-29, 28d

    section E5 - PDF
    Document Templates           :e5, 2026-04-12, 14d

    section E6 - Notificacoes
    In-App + Email               :e6, 2026-04-12, 28d

    section E7 - Dashboard
    Stats + Charts               :e7, 2026-04-26, 14d

    section E8 - Admin
    Painel + Usuarios + DOA      :e8, 2026-04-26, 28d
```

| # | Entregavel | Sprint(s) | Prioridade | Items | Modulos Mendix |
|---|---|---|---|---|---|
| E1 | [Identidade e Acesso](entregaveis/E1-identidade-acesso.md) | S1 | Critica | 3 | TN_Identity, TN_Commons |
| E2 | [Dados Mestres](entregaveis/E2-dados-mestres.md) | S1-S2 | Critica | 4 | TN_MasterData |
| E3 | [Gestao de Notas ND/NC](entregaveis/E3-gestao-notas.md) | S2-S3 | Critica | 5 | TN_Core |
| E4 | [Workflow de Aprovacao](entregaveis/E4-workflow-aprovacao.md) | S3-S4 | Critica | 4 | TN_Workflow |
| E5 | [Geracao de PDF](entregaveis/E5-geracao-pdf.md) | S4 | Alta | 2 | TN_Documents |
| E6 | [Notificacoes](entregaveis/E6-notificacoes.md) | S4-S5 | Alta | 3 | TN_Notifications |
| E7 | [Dashboard e Relatorios](entregaveis/E7-dashboard.md) | S5 | Media | 2 | TN_Dashboard |
| E8 | [Administracao](entregaveis/E8-administracao.md) | S5-S6 | Media | 3 | TN_Admin |
| **Total** | | **6 sprints** | | **26 items** | **10 modulos** |

---

## 3. Dependencias entre Entregaveis

```mermaid
graph TD
    E1["🔐 E1<br/>Identity & Access<br/>S1"] --> E2["📋 E2<br/>Master Data<br/>S1-S2"]
    E2 --> E3["📝 E3<br/>Gestao Notas<br/>S2-S3"]
    E3 --> E4["⚡ E4<br/>Workflow<br/>S3-S4"]
    E3 --> E5["📄 E5<br/>PDF<br/>S4"]
    E4 --> E6["🔔 E6<br/>Notificacoes<br/>S4-S5"]
    E5 --> E7["📊 E7<br/>Dashboard<br/>S5"]
    E6 --> E7
    E7 --> E8["⚙️ E8<br/>Admin<br/>S5-S6"]

    style E1 fill:#4CAF50,color:#fff
    style E2 fill:#2196F3,color:#fff
    style E3 fill:#F44336,color:#fff
    style E4 fill:#FF9800,color:#fff
    style E5 fill:#9C27B0,color:#fff
    style E6 fill:#00BCD4,color:#fff
    style E7 fill:#607D8B,color:#fff
    style E8 fill:#795548,color:#fff
```

---

## 4. Resumo Quantitativo por Entregavel

| Entregavel | Items | Energy | BI Medio | UI Medio | ROE Medio | Modulo |
|---|---|---|---|---|---|---|
| E1 — Identidade e Acesso | 3 | 13 | 7.0 | 6.7 | 1.53 | TN_Identity, TN_Commons |
| E2 — Dados Mestres | 4 | 34 | 7.5 | 6.8 | 0.94 | TN_MasterData |
| E3 — Gestao de Notas | 5 | 55 | 7.4 | 8.2 | 0.88 | TN_Core |
| E4 — Workflow | 4 | 29 | 9.3 | 7.5 | 1.63 | TN_Workflow |
| E5 — PDF | 2 | 16 | 6.5 | 7.0 | 1.01 | TN_Documents |
| E6 — Notificacoes | 3 | 21 | 5.7 | 7.3 | 0.78 | TN_Notifications |
| E7 — Dashboard | 2 | 18 | 5.0 | 6.0 | 0.63 | TN_Dashboard |
| E8 — Admin | 3 | 26 | 7.3 | 5.3 | 0.98 | TN_Admin |
| **TOTAL** | **26** | **212** | **7.0** | **6.9** | **1.05** | **10 modulos** |

```mermaid
pie title Distribuicao de Items por Entregavel
    "E1 (3)" : 3
    "E2 (4)" : 4
    "E3 (5)" : 5
    "E4 (4)" : 4
    "E5 (2)" : 2
    "E6 (3)" : 3
    "E7 (2)" : 2
    "E8 (3)" : 3
```

---

[← Voltar ao README](../README.md) | [Anterior: Estrategia de Testes](04-estrategia-testes.md) | [Proximo: E1 — Identidade e Acesso →](entregaveis/E1-identidade-acesso.md)
