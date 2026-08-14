# [SUB-ISSUE] #04 — formatacao-dados-auto-refresh: F01 (v4)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:02:49Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v4)

---

**Feature Pai:** `F01` | **Versão:** `v4`
**Âncora Constitucional:** `governance/constitution.md`
**Spec de Origem:** `spec_v4.md`

---

## 🎯 Escopo da Sub-issue
Esta sub-issue finaliza a aplicação adicionando formatação amigável para o usuário e recursos de observabilidade contínua. O escopo abrange a conversão das datas ISO 8601 para o formato local do usuário e a implementação de um mecanismo de polling (Auto-Refresh) controlável via interface, permitindo a atualização automática dos dados sem recarregar a página.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
*(Nenhum critério MUST HAVE mapeado para esta sub-issue de aprimoramento)*

### 🟡 SHOULD HAVE
- [ ] **SHOULD-03:** Implementar formatação amigável do `timestamp` (Horário da Coleta) para o *locale* do usuário, convertendo strings ISO 8601 para um formato de data/hora legível via API nativa (`Intl.DateTimeFormat` ou `Date.toLocaleString`).
- [ ] **SHOULD-04:** Criar um mecanismo de *Auto-Refresh* (Polling) configurável via interface (ex: um checkbox para "Atualizar a cada 5 segundos"), condicionado ao sucesso da leitura inicial do arquivo `engine_health.json`.
