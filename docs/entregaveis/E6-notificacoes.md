<div align="center">

# Entregavel 6 — Notificacoes

### TradeNotes — Notificacoes In-App, Email SMTP e Templates

[![Modulo](https://img.shields.io/badge/Modulo-TN__Notifications-00BCD4?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S4--S5-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-3-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-21-orange?style=flat-square)]()

</div>

---

[← Anterior: E5 — Geracao de PDF](E5-geracao-pdf.md) | [Proximo: E7 — Dashboard e Relatorios →](E7-dashboard.md)

---

## Resumo

Este entregavel implementa o sistema completo de notificacoes do TradeNotes. Inclui notificacoes **in-app** com badge no sino de navegacao e polling periodico, envio de **e-mail via SMTP** a cada mudanca de status utilizando o modulo Email Connector do Marketplace, e **templates HTML** com branding CNH para os e-mails enviados.

---

## Indice de Items

| # | Item de Backlog | Energy | Prioridade |
|---|---|---|---|
| 6.1 | [Notificacoes In-App](#61-notificacoes-in-app) | 8 | Alta |
| 6.2 | [Email via SMTP](#62-email-via-smtp) | 8 | Alta |
| 6.3 | [Email Templates](#63-email-templates) | 5 | Media |
| | **Total** | **21** | |

---

## 6.1 Notificacoes In-App

**Energy:** 8 | **Modulo:** TN_Notifications

### Descricao

Implementar entidade `Notification` persistente com mecanismo de polling via **Microflow Timer** para exibir notificacoes nao lidas em um **badge** no icone de sino na navegacao principal. O usuario pode visualizar a lista de notificacoes e marca-las como lidas.

### Modelo de Dados

```mermaid
erDiagram
    Notification ||--o| UserProfile : "Notification_Recipient"
    Notification ||--o| Note : "Notification_Note"

    Notification {
        String Title
        String Message
        Boolean IsRead
        DateTime CreatedAt
        Enum_NoteStatus RelatedStatus
    }
```

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Entidade | `Notification` | Notificacao persistente com titulo, mensagem, status de leitura |
| Snippet | `SNP_Notifications_Bell` | Icone de sino com badge de contagem de nao lidas |
| Microflow | `DS_Notification_CountUnread` | Data source que retorna contagem de notificacoes nao lidas |
| Microflow | `DS_Notification_ListForUser` | Data source para lista de notificacoes do usuario logado |
| Microflow | `ACT_Notification_MarkRead` | Marca notificacao individual como lida |
| Microflow | `ACT_Notification_MarkAllRead` | Marca todas as notificacoes como lidas |
| Microflow | `SUB_Notification_Create` | Cria notificacao para um destinatario especifico |
| Page | `Notification_PopUp` | Pop-up com lista de notificacoes recentes |

### Mecanismo de Polling

```mermaid
sequenceDiagram
    participant UI as SNP_Notifications_Bell
    participant MT as Microflow Timer
    participant MF as DS_Notification_CountUnread
    participant DB as Database

    loop A cada 60s (CONST_NotificationPollingInterval)
        MT->>MF: Trigger
        MF->>DB: SELECT COUNT(*)<br/>WHERE IsRead = false<br/>AND Recipient = $currentUser
        DB-->>MF: count
        MF-->>UI: Atualiza Badge
    end

    UI->>UI: Usuario clica no sino
    UI->>UI: Abre Notification_PopUp
    UI->>MF: ACT_Notification_MarkRead
    MF->>DB: UPDATE IsRead = true
```

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar entidade `Notification` no Domain Model | Atributos: Title, Message, IsRead, CreatedAt, RelatedStatus |
| A2 | Configurar associacoes | `Notification_Recipient` (UserProfile), `Notification_Note` (Note) |
| A3 | Implementar `SNP_Notifications_Bell` | Snippet com icone + Badge widget vinculado a contagem |
| A4 | Implementar `DS_Notification_CountUnread` | Retrieve + Aggregate List (Count) com XPath de usuario |
| A5 | Configurar Microflow Timer | Intervalo = `CONST_NotificationPollingInterval` (60s) |
| A6 | Implementar `ACT_Notification_MarkRead` | Change Object: IsRead = true + Commit |
| A7 | Criar pagina `Notification_PopUp` | List View com notificacoes ordenadas por CreatedAt desc |
| A8 | Configurar Entity Access Rules | Usuario so ve suas proprias notificacoes (XPath) |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Badge no sino exibe contagem correta de notificacoes nao lidas |
| CA-02 | Badge atualiza automaticamente a cada 60 segundos |
| CA-03 | Clicar no sino abre pop-up com lista de notificacoes |
| CA-04 | Notificacoes podem ser marcadas como lidas individualmente |
| CA-05 | Usuario so visualiza suas proprias notificacoes (Entity Access XPath) |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Badge exibe contagem | 3 notificacoes nao lidas | Abrir pagina | Badge mostra "3" |
| CT-02 | Marcar como lida | 3 notificacoes nao lidas | Clicar em uma notificacao | Badge atualiza para "2" |
| CT-03 | Marcar todas como lidas | 5 notificacoes nao lidas | Clicar "Marcar todas como lidas" | Badge desaparece |
| CT-04 | Polling atualiza badge | Nova notificacao criada por outro processo | Aguardar 60s | Badge atualiza automaticamente |

---

## 6.2 Email via SMTP

**Energy:** 8 | **Modulo:** TN_Notifications

### Descricao

Implementar o envio de e-mails automaticos a cada mudanca de status da nota utilizando o modulo **Email Connector** do Mendix Marketplace. O microflow `SUB_Email_SendWorkflow` e chamado pelo event handler `ACE_Note_HandleStatusChange` e resolve os destinatarios conforme o novo status da nota.

### Resolucao de Destinatarios

```mermaid
flowchart TD
    START([ACE_Note_HandleStatusChange]) --> CHECK{Status mudou?}
    CHECK -->|Nao| END_SKIP([Fim — sem acao])
    CHECK -->|Sim| SEND["SUB_Email_SendWorkflow<br/>($Note, $OldStatus, $NewStatus)"]

    SEND --> RESOLVE{Novo Status?}

    RESOLVE -->|WorkflowAprovador| R1["Destinatario: Aprovador<br/>(DOA_Approver)"]
    RESOLVE -->|AnaliseForeign| R2["Destinatario: Analista<br/>(Role = Analista)"]
    RESOLVE -->|Reprovado| R3["Destinatario: Criador<br/>(Note_Creator)"]
    RESOLVE -->|AprovadoRegistro| R4["Destinatario: Analista<br/>(Role = Analista)"]
    RESOLVE -->|RegistradoSAP| R5["Destinatario: Criador<br/>(Note_Creator)"]
    RESOLVE -->|EnviadoTradeFinance| R6["Destinatario: Trade Finance<br/>(Role = Analista)"]
    RESOLVE -->|PendenciaContabil| R7["Destinatario: Criador +<br/>Analista"]

    R1 --> TEMPLATE["SUB_Email_BuildFromTemplate<br/>Seleciona template HTML"]
    R2 --> TEMPLATE
    R3 --> TEMPLATE
    R4 --> TEMPLATE
    R5 --> TEMPLATE
    R6 --> TEMPLATE
    R7 --> TEMPLATE

    TEMPLATE --> SMTP["Email Connector<br/>Send Email via SMTP"]
    SMTP --> LOG["Commit: EmailLog"]
    LOG --> END([Fim])

    style START fill:#00BCD4,color:#fff
    style SEND fill:#9C27B0,color:#fff
    style RESOLVE fill:#FF9800,color:#fff
    style TEMPLATE fill:#2196F3,color:#fff
    style SMTP fill:#4CAF50,color:#fff
```

### Mapeamento de Destinatarios por Status

| Novo Status | Destinatario(s) | Logica de Resolucao |
|---|---|---|
| `WorkflowAprovador` | Aprovador da nota | `Note_Approver` (resolvido pela DOA) |
| `AnaliseForeign` | Analistas | Retrieve UserProfile com Role = Analista |
| `Reprovado` | Criador da nota | `Note_Creator` |
| `AprovadoRegistro` | Analistas | Retrieve UserProfile com Role = Analista |
| `RegistradoSAP` | Criador da nota | `Note_Creator` |
| `EnviadoTradeFinance` | Analistas Trade Finance | Retrieve UserProfile com Role = Analista |
| `PendenciaContabil` | Criador + Analistas | `Note_Creator` + Retrieve Role = Analista |

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Microflow | `SUB_Email_SendWorkflow` | Orquestra resolucao de destinatarios e envio |
| Microflow | `SUB_Email_ResolveRecipients` | Retorna lista de UserProfile conforme status |
| Microflow | `SUB_Email_BuildFromTemplate` | Monta corpo do e-mail a partir de template HTML |
| Constante | `CONST_SMTPHost` | Host do servidor SMTP |
| Constante | `CONST_SMTPPort` | Porta SMTP (default: 587) |
| Constante | `CONST_SystemEmailFrom` | Remetente (tradenotes@cnh.com) |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Importar modulo Email Connector do Marketplace | Configurar dependencia |
| A2 | Configurar constantes SMTP | Host, Port, From, credenciais |
| A3 | Implementar `SUB_Email_ResolveRecipients` | Logica de mapeamento status → destinatarios |
| A4 | Implementar `SUB_Email_SendWorkflow` | Orquestracao completa: resolve + template + send |
| A5 | Integrar com `ACE_Note_HandleStatusChange` | Chamar `SUB_Email_SendWorkflow` apos criar StatusHistory |
| A6 | Criar entidade `EmailLog` (opcional) | Registro de e-mails enviados para auditoria |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | E-mail enviado automaticamente a cada mudanca de status |
| CA-02 | Destinatario correto conforme tabela de mapeamento |
| CA-03 | E-mail contem NoteNumber, tipo, status anterior e novo status |
| CA-04 | Remetente configurado como `tradenotes@cnh.com` |
| CA-05 | Falha no envio de e-mail nao bloqueia a transicao de status |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Email ao submeter | Nota em NovaSolicitacao | Submeter para aprovacao | Email enviado ao Aprovador |
| CT-02 | Email ao reprovar | Nota em WorkflowAprovador | Reprovar nota | Email enviado ao Criador |
| CT-03 | Email ao registrar SAP | Nota em AprovadoRegistro | Registrar no SAP | Email enviado ao Criador |
| CT-04 | Falha SMTP nao bloqueia | Servidor SMTP indisponivel | Submeter nota | Nota transiciona normalmente, erro logado |

---

## 6.3 Email Templates

**Energy:** 5 | **Modulo:** TN_Notifications

### Descricao

Criar templates HTML com branding CNH para os e-mails enviados pelo sistema. Os templates sao armazenados como recursos do modulo e utilizam placeholders que sao substituidos dinamicamente pelo microflow `SUB_Email_BuildFromTemplate`.

### Estrutura do Template HTML

```mermaid
graph TD
    subgraph EMAIL["Template HTML — Email de Notificacao"]
        direction TB
        HEADER["Header<br/>Logo CNH + Titulo 'TradeNotes'<br/>Cor: #1a365d"]
        HEADER --> SUBJECT["Subject Line<br/>[TradeNotes] Nota #NoteNumber — NovoStatus"]
        SUBJECT --> BODY["Body<br/>Saudacao + Detalhes da Nota<br/>NoteType, Value, Currency,<br/>DealerSupplier, Motivation"]
        BODY --> STATUS["Status Badge<br/>De: StatusAnterior → Para: NovoStatus<br/>Cor conforme Enum_NoteStatus"]
        STATUS --> CTA["Call to Action<br/>Botao: 'Ver Nota no TradeNotes'<br/>Link direto para Note_Detail"]
        CTA --> FOOTER["Footer<br/>Texto padrao CNH<br/>'Este e-mail foi gerado automaticamente'"]
    end

    style EMAIL fill:#00BCD4,color:#fff
    style HEADER fill:#1a365d,color:#fff
    style SUBJECT fill:#2196F3,color:#fff
    style BODY fill:#4CAF50,color:#fff
    style STATUS fill:#FF9800,color:#fff
    style CTA fill:#9C27B0,color:#fff
    style FOOTER fill:#607D8B,color:#fff
```

### Placeholders do Template

| Placeholder | Valor | Exemplo |
|---|---|---|
| `{NoteNumber}` | `$Note/NoteNumber` | 1042 |
| `{NoteType}` | Caption de `$Note/NoteType` | Nota de Debito |
| `{OldStatus}` | Caption do status anterior | Nova Solicitacao |
| `{NewStatus}` | Caption do novo status | Aguardando Aprovador |
| `{Value}` | `$Note/Value` formatado | $ 1,500.00 |
| `{Currency}` | `$Note/Note_Currency/Code` | USD |
| `{DealerSupplier}` | `$Note/Note_DealerSupplier/Name` | ABC Motors Ltd |
| `{Motivation}` | `$Note/Motivation` (truncado 200 chars) | Ajuste de preco... |
| `{RecipientName}` | `$Recipient/Name` | Joao Silva |
| `{NoteURL}` | Deep link para a nota | https://tradenotes.cnh.com/note/1042 |
| `{StatusColor}` | Cor hexadecimal do badge | #FF9800 |

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Recurso | `email_template_status_change.html` | Template principal de mudanca de status |
| Recurso | `email_template_header.html` | Header reutilizavel com logo CNH |
| Recurso | `email_template_footer.html` | Footer reutilizavel com disclaimer |
| Microflow | `SUB_Email_BuildFromTemplate` | Substitui placeholders e monta HTML final |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar template HTML principal | Layout responsivo com branding CNH |
| A2 | Criar header e footer reutilizaveis | Componentes HTML compartilhados |
| A3 | Implementar `SUB_Email_BuildFromTemplate` | String replace dos placeholders |
| A4 | Definir estilos inline | CSS inline para compatibilidade com clientes de e-mail |
| A5 | Testar renderizacao cross-client | Gmail, Outlook, Apple Mail |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Template renderiza corretamente em Gmail, Outlook e Apple Mail |
| CA-02 | Logo CNH visivel no header |
| CA-03 | Badge de status usa cor correta conforme Enum_NoteStatus |
| CA-04 | Botao "Ver Nota" linka diretamente para a pagina de detalhe |
| CA-05 | Footer contem disclaimer de e-mail automatico |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Renderizacao Gmail | Template com dados de teste | Enviar e-mail de teste | Layout correto no Gmail |
| CT-02 | Renderizacao Outlook | Template com dados de teste | Enviar e-mail de teste | Layout correto no Outlook |
| CT-03 | Deep link funcional | E-mail recebido | Clicar "Ver Nota" | Abre pagina da nota no TradeNotes |

---

## Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-34 | `TEST_Notification_CreatedOnStatusChange` | Notificacao criada ao mudar status |
| UT-35 | `TEST_Notification_MarkAsRead` | Marcar como lida atualiza IsRead = true e contagem |
| UT-36 | `TEST_Notification_CountUnread` | Contagem correta de notificacoes nao lidas por usuario |

---

## Dependencias

```mermaid
graph LR
    E3["E3 — Gestao de Notas<br/>(Note entity)"] --> E6["E6 — Notificacoes"]
    E4["E4 — Workflow<br/>(Status transitions)"] --> E6
    E1["E1 — Identidade<br/>(UserProfile)"] --> E6

    style E1 fill:#4CAF50,color:#fff
    style E3 fill:#F44336,color:#fff
    style E4 fill:#FF9800,color:#fff
    style E6 fill:#00BCD4,color:#fff
```

| Dependencia | Modulo | Motivo |
|---|---|---|
| E1 — Identidade e Acesso | TN_Identity | UserProfile para destinatarios e associacao Notification_Recipient |
| E3 — Gestao de Notas | TN_Core | Entidade `Note` e associacao Notification_Note |
| E4 — Workflow | TN_Workflow | Event handler `ACE_Note_HandleStatusChange` dispara notificacoes |

---

[← Anterior: E5 — Geracao de PDF](E5-geracao-pdf.md) | [Proximo: E7 — Dashboard e Relatorios →](E7-dashboard.md)
