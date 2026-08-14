# [SUB-ISSUE] #01 — scaffold-base-estrutura-visual: F01 (v4)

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
Esta sub-issue foca na criação da fundação da aplicação Single-Page (SPA) Zero-Dependency. O objetivo é estabelecer o arquivo único `status.html`, configurar a marcação HTML5 semântica e construir a estrutura da tabela de exibição de dados, garantindo que o arquivo seja executável nativamente pelo navegador através do sistema de arquivos local.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** A aplicação inteira (HTML, CSS, JS) deve estar encapsulada em um único arquivo nomeado `status.html`.
- [ ] **MUST-03:** A interface deve renderizar uma tabela contendo exatamente 4 colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- [ ] **MUST-04:** O arquivo deve ser executável diretamente do sistema de arquivos (operando sob o protocolo `file://`).

### 🟡 SHOULD HAVE
*(Nenhum critério SHOULD HAVE mapeado para esta sub-issue estrutural inicial)*
