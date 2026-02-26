<div align="center">

# Entregavel 5 — Geracao de PDF

### TradeNotes — Document Templates, Geracao e Download de PDF

[![Modulo](https://img.shields.io/badge/Modulo-TN__Documents-9C27B0?style=flat-square)]()
[![Sprint](https://img.shields.io/badge/Sprint-S4-blue?style=flat-square)]()
[![Items](https://img.shields.io/badge/Items-2-green?style=flat-square)]()
[![Energy](https://img.shields.io/badge/Energy-16-orange?style=flat-square)]()

</div>

---

[← Anterior: E4 — Workflow de Aprovacao](E4-workflow-aprovacao.md) | [Proximo: E6 — Notificacoes →](E6-notificacoes.md)

---

## Resumo

Este entregavel implementa a geracao nativa de PDF utilizando **Document Templates** do Mendix Studio Pro. Dois templates sao criados — `DT_DebtNote` (Nota de Debito) e `DT_CreditNote` (Nota de Credito) — seguindo o layout exigido pela area de Foreign Operations para envio aos bancos. O modulo tambem disponibiliza acoes de visualizacao e download do documento gerado.

---

## Indice de Items

| # | Item de Backlog | Energy | Prioridade |
|---|---|---|---|
| 5.1 | [Gerar PDF (Document Templates)](#51-gerar-pdf-document-templates) | 13 | Alta |
| 5.2 | [Visualizacao e Download](#52-visualizacao-e-download) | 3 | Alta |
| | **Total** | **16** | |

---

## 5.1 Gerar PDF (Document Templates)

**Energy:** 13 | **Modulo:** TN_Documents

### Descricao

Implementar dois **Document Templates** nativos do Mendix (`DT_DebtNote` e `DT_CreditNote`) que geram o PDF completo da nota. O microflow `ACT_Note_GeneratePDF` orquestra a geracao utilizando a atividade **Generate Document** seguida de **Download File**.

### Estrutura do Document Template

Cada template (ND e NC) contem as seguintes secoes:

```mermaid
graph TD
    subgraph DT["Document Template (DT_DebtNote / DT_CreditNote)"]
        direction TB
        H["Header CNH<br/>Logo + Titulo (DEBIT NOTE / CREDIT NOTE)<br/>NoteNumber + Data"]
        H --> EI["Entity Info<br/>DealerSupplier Name, SAPCode,<br/>ECommerceCode, Type"]
        EI --> LC["Location & Currency<br/>Country, BusinessLocation,<br/>Currency (Code + Symbol)"]
        LC --> AC["Accounting<br/>GeneralAccount, SupplierAccount,<br/>ClientAccount, ProfitCenter, CostCenter"]
        AC --> MO["Motivation<br/>Justificativa completa<br/>+ MaterialCode (se aplicavel)"]
        MO --> BD["Bank Details<br/>BankDetail associado a nota<br/>Agencia, Conta, SWIFT"]
        BD --> RQ["Requester<br/>UserProfile do Criador<br/>Department, Division"]
    end

    style DT fill:#9C27B0,color:#fff
    style H fill:#1a365d,color:#fff
    style EI fill:#2196F3,color:#fff
    style LC fill:#4CAF50,color:#fff
    style AC fill:#FF9800,color:#fff
    style MO fill:#607D8B,color:#fff
    style BD fill:#00BCD4,color:#fff
    style RQ fill:#795548,color:#fff
```

### Fluxo de Geracao de PDF

```mermaid
flowchart TD
    START([Botao Gerar PDF]) --> ACT["ACT_Note_GeneratePDF"]
    ACT --> VAL{VAL_Note_CanGeneratePDF<br/>Status in<br/>AprovadoRegistro,<br/>RegistradoSAP?}
    VAL -->|Nao| ERR[Validation Feedback:<br/>PDF so disponivel apos aprovacao]
    VAL -->|Sim| TYPE{NoteType?}
    TYPE -->|ND| DTND["Generate Document<br/>Template: DT_DebtNote<br/>Parameter: $Note"]
    TYPE -->|NC| DTNC["Generate Document<br/>Template: DT_CreditNote<br/>Parameter: $Note"]
    DTND --> STORE["Commit: FileDocument<br/>(PDF armazenado)"]
    DTNC --> STORE
    STORE --> DL["Download File<br/>Show in Browser = true"]
    DL --> END([Fim])

    style START fill:#4CAF50,color:#fff
    style ACT fill:#9C27B0,color:#fff
    style VAL fill:#FF9800,color:#fff
    style DTND fill:#2196F3,color:#fff
    style DTNC fill:#2196F3,color:#fff
    style STORE fill:#607D8B,color:#fff
    style DL fill:#00BCD4,color:#fff
```

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Document Template | `DT_DebtNote` | Template para Nota de Debito — titulo "DEBIT NOTE" |
| Document Template | `DT_CreditNote` | Template para Nota de Credito — titulo "CREDIT NOTE" |
| Microflow | `ACT_Note_GeneratePDF` | Orquestra validacao, selecao de template, geracao e download |
| Microflow | `VAL_Note_CanGeneratePDF` | Valida se status permite geracao de PDF |
| Microflow | `SUB_Note_SelectTemplate` | Retorna o template correto com base no NoteType |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Criar Document Template `DT_DebtNote` | Layout completo com 7 secoes, parametro `Note` |
| A2 | Criar Document Template `DT_CreditNote` | Mesmo layout, titulo "CREDIT NOTE" |
| A3 | Implementar `ACT_Note_GeneratePDF` | Generate Document + Download File |
| A4 | Implementar `VAL_Note_CanGeneratePDF` | Verificar status da nota |
| A5 | Configurar Microflow Access | Analista e Criador podem gerar PDF |
| A6 | Adicionar logo CNH ao template | Imagem no Header do Document Template |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | PDF gerado contem todas as 7 secoes (Header, Entity Info, Location/Currency, Accounting, Motivation, Bank Details, Requester) |
| CA-02 | Titulo do PDF reflete o tipo da nota ("DEBIT NOTE" ou "CREDIT NOTE") |
| CA-03 | PDF so pode ser gerado para notas com status `AprovadoRegistro` ou `RegistradoSAP` |
| CA-04 | PDF inclui logo CNH no header |
| CA-05 | Valores monetarios formatados com simbolo da moeda e 2 casas decimais |

### Testes Unitarios

| ID | Microflow de Teste | O que Valida |
|---|---|---|
| UT-37 | `TEST_Documents_GeneratePDF_ND` | PDF gerado para ND com titulo "DEBIT NOTE" |
| UT-38 | `TEST_Documents_GeneratePDF_NC` | PDF gerado para NC com titulo "CREDIT NOTE" |
| UT-39 | `TEST_Documents_GeneratePDF_MinimalFields` | PDF gerado com campos minimos obrigatorios |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Gerar PDF de ND aprovada | Nota ND com status `AprovadoRegistro` | Clicar "Gerar PDF" | PDF aberto no navegador com titulo "DEBIT NOTE" |
| CT-02 | Gerar PDF de NC registrada | Nota NC com status `RegistradoSAP` | Clicar "Gerar PDF" | PDF aberto no navegador com titulo "CREDIT NOTE" |
| CT-03 | Tentar gerar PDF de nota em analise | Nota com status `AnaliseForeign` | Clicar "Gerar PDF" | Mensagem de erro: PDF indisponivel |
| CT-04 | Verificar secoes do PDF | Nota ND completa | Gerar PDF e inspecionar | Todas as 7 secoes presentes |
| CT-05 | Verificar formatacao monetaria | Nota com Value = 1500.50, Currency = USD | Gerar PDF | Valor exibido como "$ 1,500.50" |

---

## 5.2 Visualizacao e Download

**Energy:** 3 | **Modulo:** TN_Documents

### Descricao

Dois microflows complementares permitem ao usuario visualizar o PDF no navegador ou fazer o download direto do arquivo. Ambos reutilizam o PDF previamente gerado e armazenado como `FileDocument`.

### Artefatos

| Tipo | Nome | Descricao |
|---|---|---|
| Microflow | `ACT_Note_ViewPDF` | Abre o PDF no navegador (`Show in Browser = true`) |
| Microflow | `ACT_Note_DownloadPDF` | Faz download do PDF (`Show in Browser = false`) |

### Atividades

| # | Atividade | Descricao |
|---|---|---|
| A1 | Implementar `ACT_Note_ViewPDF` | Retrieve FileDocument + Download File (Show in Browser = true) |
| A2 | Implementar `ACT_Note_DownloadPDF` | Retrieve FileDocument + Download File (Show in Browser = false) |
| A3 | Adicionar botoes na pagina `Note_Detail` | Botao "Visualizar PDF" e "Baixar PDF" |
| A4 | Configurar visibilidade condicional | Botoes visiveis apenas quando PDF ja foi gerado |

### Criterios de Aceitacao

| # | Criterio |
|---|---|
| CA-01 | Botao "Visualizar PDF" abre o documento em nova aba do navegador |
| CA-02 | Botao "Baixar PDF" inicia o download do arquivo |
| CA-03 | Botoes so aparecem quando o PDF ja foi gerado para a nota |

### Casos de Teste

| # | Cenario | Pre-condicao | Acao | Resultado Esperado |
|---|---|---|---|---|
| CT-01 | Visualizar PDF no navegador | Nota com PDF gerado | Clicar "Visualizar PDF" | PDF abre em nova aba |
| CT-02 | Download do PDF | Nota com PDF gerado | Clicar "Baixar PDF" | Download iniciado |
| CT-03 | Botoes ocultos sem PDF | Nota sem PDF gerado | Abrir detalhe da nota | Botoes de PDF nao visiveis |

---

## Dependencias

```mermaid
graph LR
    E3["E3 — Gestao de Notas<br/>(Note entity)"] --> E5["E5 — Geracao de PDF"]
    E4["E4 — Workflow<br/>(Status AprovadoRegistro)"] --> E5

    style E3 fill:#F44336,color:#fff
    style E4 fill:#FF9800,color:#fff
    style E5 fill:#9C27B0,color:#fff
```

| Dependencia | Modulo | Motivo |
|---|---|---|
| E3 — Gestao de Notas | TN_Core | Entidade `Note` e associacoes necessarias para o template |
| E4 — Workflow | TN_Workflow | Status `AprovadoRegistro` e `RegistradoSAP` como pre-condicao |

---

[← Anterior: E4 — Workflow de Aprovacao](E4-workflow-aprovacao.md) | [Proximo: E6 — Notificacoes →](E6-notificacoes.md)
