# [SUB-ISSUE] #01 — estrutura-base-estilizacao: F01 (v2)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:59:22Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v2)

---

**Feature Pai:** `F01` | **Versão:** `v2` | **Label:** `antigravity:ready`
**Âncora Constitucional:** `governance/constitution.md`
**Spec de Origem:** `spec_v2.md`

---

## 🎯 Escopo da Sub-issue
Esta sub-issue é responsável por criar o arquivo principal e estabelecer a fundação visual e estrutural do dashboard. O objetivo é gerar um único arquivo HTML contendo a marcação semântica e o CSS encapsulado (*Vanilla*), sem depender de bibliotecas externas. A interface deve apresentar uma tabela responsiva com as colunas exatas definidas na especificação, pronta para receber os dados dinâmicos.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O artefato entregue deve ser um único arquivo nomeado `status.html` criado na raiz do projeto (ou diretório designado) (Ref: MH-01).
- [ ] **MUST-02:** O arquivo deve ser construído exclusivamente com HTML e CSS nativos (*Vanilla*), sem nenhuma chamada a CDNs, frameworks ou arquivos externos de estilo (Ref: MH-02).
- [ ] **MUST-03:** A interface deve renderizar estaticamente uma tabela contendo exatamente quatro colunas: "Nome do Engine", "Status", "Latência (ms)" e "Horário da Coleta" (Ref: MH-04).

### 🟡 SHOULD HAVE
- [ ] **SHOULD-01:** O CSS encapsulado na tag `<style>` deve prover um layout responsivo básico (ex: usando `overflow-x: auto` na tabela), garantindo legibilidade em diferentes tamanhos de janela (Ref: SH-03).
