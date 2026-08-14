# [SUB-ISSUE] #02 — integracao-dados-tratamento-cors: F01 (v4)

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
Esta sub-issue implementa a camada de comportamento (Vanilla JS) responsável por consumir o estado materializado. O escopo inclui a leitura do arquivo local `engine_health.json`, a hidratação da tabela criada na sub-issue anterior com os dados obtidos e, criticamente, a implementação de um tratamento de exceção robusto para bloqueios de segurança (CORS) inerentes ao protocolo `file://`.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-02:** A aplicação deve ler os dados do arquivo `engine_health.json` utilizando APIs nativas do navegador (ex: Fetch API).
- [ ] **MUST-05:** Caso a política de segurança do navegador bloqueie a leitura de arquivos locais via `fetch` no protocolo `file://`, a aplicação deve capturar a exceção e exibir uma mensagem de erro amigável e diagnóstica na interface, explicando a limitação do navegador, em vez de falhar silenciosamente.

### 🟡 SHOULD HAVE
*(Nenhum critério SHOULD HAVE mapeado para esta sub-issue de integração base)*
