<div align="center">

# Entregavel 7 — Dashboard e Relatorios

### TradeNotes — Estatisticas, Cards de Status e Graficos Mensais

[![Modulo](https://img.shields.io/badge/Modulo-TN__Dashboard-607D8B?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S5-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-2-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-18-orange?style=flat-square)]()

</div>

---

[← Anterior: E6 — Notificacoes](E6-notificacoes.md) | [Proximo: E8 — Administracao →](E8-administracao.md)

---

## Resumo

Este entregavel implementa a pagina principal **Dashboard_Home** do TradeNotes com visao gerencial completa. Inclui cards de status com contagem por estado, lista de acoes pendentes do usuario logado, grid de notas recentes e graficos mensais (barras + linhas) utilizando o widget **Charts** do Mendix Marketplace. Todos os dados sao alimentados por **Non-Persistable Entities (NPE)** preenchidas via microflows de agregacao.

---

## Indice de Items

| # | Item de Backlog | Energy | Prioridade |
|---|---|---|---|
| 7.1 | [Dashboard Stats](#71-dashboard-stats) | 13 | Media |
| 7.2 | [Graficos Mensais](#72-graficos-mensais) | 5 | Media |
| | **Total** | **18** | |

---

## 7.1 Dashboard Stats

**Energy:** 13 | **Modulo:** TN_Dashboard

### Descricao

Implementar a pagina `Dashboard_Home` como pagina inicial do sistema, contendo uma **galeria de 9 cards de status** (um por cada valor de `Enum_NoteStatus`), uma **lista de acoes pendentes** do usuario logado e um **Data Grid 2** com as notas mais recentes. Os dados sao alimentados pela NPE `NPE_NoteStats` populada pelo microflow `DS_Dashboard_Stats` que utiliza **Aggregate List** para calcular contagens e totais.

### Layout do Dashboard

```mermaid
graph TD
    subgraph DASH["Dashboard_Home"]
        direction TB

        subgraph HEADER["Header Section"]
            TITLE["Titulo: Dashboard TradeNotes<br/>Saudacao: Bem-vindo, {UserName}"]
        end

        subgraph CARDS["Gallery — 9 Status Cards (NPE_NoteStats)"]
            direction LR
            C1["NovaSolicitacao<br/>🔵 12 notas<br/>R$ 45.200"]
            C2["WorkflowAprovador<br/>🟠 5 notas<br/>R$ 18.700"]
            C3["AnaliseForeign<br/>🟣 3 notas<br/>R$ 22.100"]
            C4["AprovadoRegistro<br/>🟢 2 notas<br/>R$ 8.500"]
            C5["Reprovado<br/>🔴 4 notas<br/>R$ 15.300"]
            C6["EnviadoTF<br/>🔵 1 nota<br/>R$ 3.200"]
            C7["PendContabil<br/>🟡 2 notas<br/>R$ 7.800"]
            C8["RegistradoSAP<br/>✅ 28 notas<br/>R$ 120.000"]
            C9["ForaPeriodo<br/>⚪ 1 nota<br/>R$ 2.400"]
        end

        subgraph PENDING["Acoes Pendentes — List View"]
            P1["Notas aguardando acao<br/>do usuario logado<br/>(filtrado por Role)"]
        end

        subgraph RECENT["Notas Recentes — Data Grid 2"]
            R1["Ultimas 20 notas<br/>NoteNumber | Tipo | Status | Valor<br/>DealerSupplier | Data"]
        end
    end

    style DASH fill:#607D8B,color:#fff
    style HEADER fill:#1a365d,color:#fff
    style CARDS fill:#2196F3,color:#fff
    style PENDING fill:#FF9800,color:#fff
    style RECENT fill:#4CAF50,color:#fff
```

### NPE_NoteStats (Non-Persistable Entity)

| Atributo | Tipo | Descricao |
|---|---|---|
| `StatusCaption` | String | Caption do status (ex: "Nova Solicitacao") |
| `StatusEnum` | Enum_NoteStatus | Valor do enum para filtro |
| `Count` | Integer | Quantidade de notas nesse status |
| `TotalValue` | Decimal | Soma dos valores das notas nesse status |
| `BadgeColor` | String | Cor hexadecimal para o card |

### Fluxo de Dados

```mermaid
flowchart TD
    PAGE([Dashboard_Home carrega]) --> DS["DS_Dashboard_Stats"]
    DS --> LOOP["Loop: para cada Enum_NoteStatus"]
    LOOP --> AGG["Aggregate List<br/>COUNT + SUM(Value)<br/>WHERE Status = $currentEnum"]
    AGG --> CREATE["Create Object: NPE_NoteStats<br/>StatusCaption, Count, TotalValue, BadgeColor"]
    CREATE --> LOOP
    LOOP -->|Fim do loop| RETURN["Return: List of NPE_NoteStats"]
    RETURN --> GALLERY["Gallery Widget<br/>9 Cards"]

    PAGE --> DS_PEND["DS_Dashboard_PendingActions"]
    DS_PEND --> XPATH["Retrieve Notes<br/>XPath por Role:<br/>Criador: Status = Reprovado<br/>Aprovador: Status = WorkflowAprovador<br/>Analista: Status = AnaliseForeign"]
    XPATH --> LV["List View<br/>Acoes Pendentes"]

    PAGE --> DS_REC["DS_Dashboard_RecentNotes"]
    DS_REC --> RETRIEVE["Retrieve Notes<br/>Sort: CreatedAt DESC<br/>Limit: 20"]
    RETRIEVE --> DG["Data Grid 2<br/>Notas Recentes"]

    style PAGE fill:#607D8B,color:#fff
    style DS fill:#2196F3,color:#fff
    style AGG fill:#9C27B0,color:#fff
    style GALLERY fill:#4CAF50,color:#fff
    style LV fill:#FF9800,color:#fff
    style DG fill:#00BCD4,color:#fff
```

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Page | `Dashboard_Home` | Pagina inicial com layout completo do dashboard |
| NPE | `NPE_NoteStats` | Entidade nao-persistente para estatisticas por status |
| Microflow | `DS_Dashboard_Stats` | Popula lista de NPE_NoteStats via Aggregate List |
| Microflow | `DS_Dashboard_PendingActions` | Retorna notas pendentes de acao do usuario logado |
| Microflow | `DS_Dashboard_RecentNotes` | Retorna ultimas 20 notas ordenadas por data |
| Snippet | `SNP_Dashboard_StatusCard` | Card individual com contagem, valor e cor |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar NPE `NPE_NoteStats` no Domain Model | Atributos: StatusCaption, StatusEnum, Count, TotalValue, BadgeColor |
| A2 | Implementar `DS_Dashboard_Stats` | Loop por Enum_NoteStatus + Aggregate List |
| A3 | Criar pagina `Dashboard_Home` | Layout com 3 secoes: Cards, Pendentes, Recentes |
| A4 | Configurar Gallery widget | Data source: DS_Dashboard_Stats, template: SNP_Dashboard_StatusCard |
| A5 | Implementar `DS_Dashboard_PendingActions` | XPath filtrado por role do usuario logado |
| A6 | Configurar Data Grid 2 para notas recentes | Colunas: NoteNumber, Tipo, Status, Valor, DealerSupplier, Data |
| A7 | Implementar `DS_Dashboard_RecentNotes` | Retrieve com Sort desc e Range limit 20 |
| A8 | Criar `SNP_Dashboard_StatusCard` | Snippet com texto de contagem, valor total e cor de fundo |
| A9 | Configurar navegacao padrao | Dashboard_Home como pagina inicial apos login |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Dashboard exibe 9 cards de status com contagem e valor total corretos |
| CA-02 | Cards usam cores consistentes com o Enum_NoteStatus |
| CA-03 | Lista de acoes pendentes filtra por role do usuario logado |
| CA-04 | Data Grid 2 exibe as 20 notas mais recentes com paginacao |
| CA-05 | Dashboard e a pagina inicial do sistema apos login |
| CA-06 | Dados atualizam ao recarregar a pagina |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Cards exibem contagem correta | 10 notas em diversos status | Abrir dashboard | Soma dos cards = 10 |
| CT-02 | Pendencias do Criador | 2 notas reprovadas do usuario | Login como Criador | Lista pendente mostra 2 notas |
| CT-03 | Pendencias do Aprovador | 3 notas em WorkflowAprovador | Login como Aprovador | Lista pendente mostra 3 notas |
| CT-04 | Notas recentes ordenadas | 25 notas criadas | Abrir dashboard | Grid mostra 20 notas, mais recente primeiro |
| CT-05 | Dashboard vazio | Nenhuma nota no sistema | Abrir dashboard | Cards mostram 0 notas, listas vazias |

---

## 7.2 Graficos Mensais

**Energy:** 5 | **Modulo:** TN_Dashboard

### Descricao

Implementar graficos de barras e linhas utilizando o widget **Charts** do Mendix Marketplace para visualizacao de tendencias mensais. Os dados sao alimentados pela NPE `NPE_MonthlyStats` preenchida por microflow que agrega notas por mes.

### Graficos

```mermaid
graph LR
    subgraph CHARTS["Secao de Graficos — Dashboard_Home"]
        direction TB
        BAR["Grafico de Barras<br/>Notas criadas por mes<br/>(ultimos 12 meses)<br/>Eixo X: Mes/Ano<br/>Eixo Y: Quantidade"]
        LINE["Grafico de Linhas<br/>Valor total por mes<br/>(ultimos 12 meses)<br/>Eixo X: Mes/Ano<br/>Eixo Y: Valor (R$)"]
    end

    style CHARTS fill:#607D8B,color:#fff
    style BAR fill:#2196F3,color:#fff
    style LINE fill:#4CAF50,color:#fff
```

### NPE_MonthlyStats (Non-Persistable Entity)

| Atributo | Tipo | Descricao |
|---|---|---|
| `MonthYear` | String | Mes/Ano formatado (ex: "Jan/2026") |
| `SortOrder` | Integer | Ordem numerica para sort (ex: 202601) |
| `NoteCount` | Integer | Quantidade de notas criadas no mes |
| `TotalValue` | Decimal | Soma dos valores das notas no mes |
| `NDCount` | Integer | Quantidade de notas ND no mes |
| `NCCount` | Integer | Quantidade de notas NC no mes |

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| NPE | `NPE_MonthlyStats` | Entidade nao-persistente para dados mensais |
| Microflow | `DS_Dashboard_MonthlyStats` | Agrega notas por mes (ultimos 12 meses) |
| Widget | Charts (Marketplace) | Bar Chart + Line Chart |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Importar widget Charts do Marketplace | Adicionar ao projeto |
| A2 | Criar NPE `NPE_MonthlyStats` no Domain Model | Atributos mensais |
| A3 | Implementar `DS_Dashboard_MonthlyStats` | Loop 12 meses + Aggregate List por periodo |
| A4 | Configurar Bar Chart | Data source: DS_Dashboard_MonthlyStats, Series: NoteCount |
| A5 | Configurar Line Chart | Data source: DS_Dashboard_MonthlyStats, Series: TotalValue |
| A6 | Adicionar secao de graficos ao Dashboard_Home | Abaixo dos cards de status |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Grafico de barras exibe notas criadas por mes nos ultimos 12 meses |
| CA-02 | Grafico de linhas exibe valor total por mes nos ultimos 12 meses |
| CA-03 | Graficos sao responsivos e se adaptam ao tamanho da tela |
| CA-04 | Meses sem notas exibem valor zero (sem gaps) |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Grafico com dados | Notas em 6 meses diferentes | Abrir dashboard | Barras para 6 meses, zeros nos demais |
| CT-02 | Grafico vazio | Nenhuma nota | Abrir dashboard | Graficos exibem 12 meses com valor zero |
| CT-03 | Responsividade | Tela reduzida (tablet) | Redimensionar navegador | Graficos se adaptam sem cortar dados |

---

## Dependencias

```mermaid
graph LR
    E3["E3 — Gestao de Notas<br/>(Note entity)"] --> E7["E7 — Dashboard"]
    E5["E5 — PDF<br/>(Status final)"] --> E7
    E6["E6 — Notificacoes<br/>(Status changes)"] --> E7

    style E3 fill:#F44336,color:#fff
    style E5 fill:#9C27B0,color:#fff
    style E6 fill:#00BCD4,color:#fff
    style E7 fill:#607D8B,color:#fff
```

| Dependencia | Modulo | Motivo |
|---|---|---|
| E3 — Gestao de Notas | TN_Core | Entidade `Note` como fonte de dados para agregacoes |
| E5 — Geracao de PDF | TN_Documents | Notas em status finais alimentam estatisticas completas |
| E6 — Notificacoes | TN_Notifications | Transicoes de status geram dados para graficos mensais |

---

[← Anterior: E6 — Notificacoes](E6-notificacoes.md) | [Proximo: E8 — Administracao →](E8-administracao.md)
