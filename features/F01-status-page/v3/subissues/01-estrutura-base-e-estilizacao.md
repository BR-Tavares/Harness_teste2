# [SUB-ISSUE] #01 — estrutura-base-e-estilizacao: F01 (v3)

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
Esta sub-issue foca na criação do artefato monolítico `status.html` e na definição da estrutura visual da interface (Zero-Build). O objetivo é estabelecer o arquivo único com o boilerplate HTML5, construir a tabela com as colunas exigidas para a exibição da telemetria e aplicar a estilização semântica nativa, garantindo o isolamento total de dependências externas.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O entregável deve ser um único arquivo nomeado `status.html`.
- [ ] **MUST-02:** O arquivo deve conter HTML, CSS e JavaScript nativos, sem nenhuma tag `<link>` ou `<script>` apontando para recursos externos na internet.
- [ ] **MUST-04:** A interface deve renderizar uma tabela HTML contendo exatamente as 4 colunas especificadas: Nome, Status, Latência (ms) e Horário.

### 🟡 SHOULD HAVE
- [ ] **SHOULD-02:** Aplicar estilização CSS semântica para indicar a saúde do engine (ex: verde para status saudável/online, vermelho para falha/offline).
