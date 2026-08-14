# [SUB-ISSUE] #02 — ingestao-de-dados-e-resiliencia: F01 (v3)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T15:06:50Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v3)

---

**Feature Pai:** `F01` | **Versão:** `v3` | **Label:** `antigravity:ready`
**Âncora Constitucional:** `governance/constitution.md`
**Spec de Origem:** `spec_v3.md`

---

## 🎯 Escopo da Sub-issue
Esta sub-issue aborda a implementação do motor de ingestão de dados via JavaScript nativo e a resiliência da aplicação. O escopo inclui a leitura assíncrona do arquivo `engine_health.json` operando estritamente sob o protocolo `file://`, a injeção dinâmica dos dados na tabela HTML, a formatação legível de datas e a implementação de degradação graciosa (Graceful Degradation) para lidar com possíveis bloqueios de CORS do navegador.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-03:** O script interno deve realizar a leitura do arquivo local `engine_health.json` (assumindo que esteja no mesmo diretório).
- [ ] **MUST-05:** O arquivo deve ser capaz de ser aberto e executado com sucesso diretamente via protocolo `file://` em um navegador moderno.

### 🟡 SHOULD HAVE
- [ ] **SHOULD-01:** Implementar tratamento de erros resiliente (Graceful Degradation). Caso o navegador bloqueie a leitura do JSON via protocolo `file://` devido a políticas de CORS estritas, a interface deve exibir uma mensagem de erro clara e amigável orientando o usuário sobre a restrição.
- [ ] **SHOULD-03:** Formatar o "Horário da coleta" para um padrão de leitura humano (ex: `DD/MM/YYYY HH:MM:SS`), caso o JSON forneça um timestamp bruto (ISO 8601 ou Epoch).
