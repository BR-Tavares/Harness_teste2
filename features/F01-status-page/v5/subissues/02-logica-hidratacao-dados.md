# [SUB-ISSUE] #02 — logica-hidratacao-dados: F01 (v5)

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
Implementar a lógica central em JavaScript (Vanilla) dentro do arquivo `status.html` para manipular o DOM e renderizar os dados. O escopo abrange a criação de uma função que recebe o payload JSON parseado, itera sobre os motores de IA e injeta as linhas correspondentes na tabela de forma segura, aplicando as classes visuais semânticas de acordo com o status de cada motor.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O script de hidratação (`<script>`) deve estar contido no mesmo arquivo único `status.html`.
- [ ] **MUST-04:** A lógica deve preencher corretamente as 4 colunas exigidas na tabela (Nome do Engine, Status, Latência, Horário da Coleta) a partir dos dados fornecidos.

### 🟡 SHOULD HAVE
- [ ] **SHOULD-02:** Aplicar *Feedback Visual Semântico* na tabela (ex: indicativos visuais em verde para status saudável/online e vermelho para falhas/offline) utilizando as classes CSS previamente criadas.
