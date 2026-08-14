# [SUB-ISSUE] #01 — scaffold-estilizacao-base: F01 (v5)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:08:23Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1.0`
- **Status do Artefato:** Normativo / Ativo (v5)

---

**Feature Pai:** `F01` | **Versão:** `v5`
**Âncora Constitucional:** `governance/constitution.md`
**Spec de Origem:** `spec_v5.md`

---

## 🎯 Escopo da Sub-issue
Criar a fundação do arquivo único `status.html` contendo a estrutura HTML5 e a estilização CSS embutida. O escopo inclui a definição da tabela vazia com os cabeçalhos corretos, a criação de classes CSS semânticas para os estados dos motores e a garantia de que o design seja responsivo utilizando fontes do sistema, sem qualquer dependência externa de rede.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O artefato final deve ser um único arquivo HTML (`status.html`), contendo toda a marcação e estilização (`<style>`).
- [ ] **MUST-04:** A interface deve apresentar uma tabela HTML (`<table>`) contendo exatamente 4 colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- [ ] **MUST-05:** O artefato não deve realizar nenhuma requisição de rede para recursos externos (fontes, estilos, scripts).

### 🟡 SHOULD HAVE
- [ ] **SHOULD-03:** O design da tabela e da página deve ser responsivo e possuir uma tipografia limpa utilizando fontes seguras do sistema (*System Fonts*), garantindo legibilidade sem CSS externo.
