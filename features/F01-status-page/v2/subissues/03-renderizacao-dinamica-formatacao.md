# [SUB-ISSUE] #03 — renderizacao-dinamica-formatacao: F01 (v2)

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
Esta sub-issue finaliza o dashboard conectando os dados ingeridos à interface visual. O objetivo é processar o objeto JSON carregado e injetar dinamicamente as linhas na tabela HTML criada na primeira sub-issue. Além disso, deve-se aplicar formatação amigável para datas e *feedback* visual semântico baseado no status de saúde de cada *engine*.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O script deve iterar sobre os dados do JSON carregado e renderizar dinamicamente as linhas da tabela, preenchendo corretamente as colunas "Nome do Engine", "Status", "Latência (ms)" e "Horário da Coleta" (Ref: MH-04, MH-05).

### 🟡 SHOULD HAVE
- [ ] **SHOULD-01:** Implementar *feedback* visual semântico na tabela baseado no status (ex: texto, cor de fundo ou ícone verde para *healthy*/online, vermelho para *unhealthy*/offline) (Ref: SH-01).
- [ ] **SHOULD-02:** Formatar adequadamente a coluna "Horário da Coleta" para um formato de data/hora legível por humanos (ex: `DD/MM/YYYY HH:MM:SS`), convertendo o *timestamp* bruto fornecido pelo JSON (Ref: SH-04).
