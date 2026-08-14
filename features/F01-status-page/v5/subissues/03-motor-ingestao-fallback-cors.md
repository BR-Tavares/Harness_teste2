# [SUB-ISSUE] #03 — motor-ingestao-fallback-cors: F01 (v5)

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
Implementar o mecanismo de leitura do arquivo `engine_health.json` garantindo o funcionamento sob o protocolo `file://`. O escopo inclui a tentativa primária de leitura via `fetch` e a implementação de uma degradação graciosa (fallback) utilizando a API `FileReader` e um input de arquivo, caso as políticas de CORS do navegador bloqueiem a requisição automática.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-02:** O arquivo deve abrir e renderizar os dados corretamente quando executado diretamente do sistema de arquivos (via protocolo `file://`), sem depender de um `localhost`.
- [ ] **MUST-03:** A lógica de cliente deve ler/processar o arquivo local `engine_health.json`.

### 🟡 SHOULD HAVE
- [ ] **SHOULD-01:** Implementar tratamento de exceção elegante (*Graceful Degradation*). Se o arquivo não for encontrado ou a leitura for bloqueada pelo CORS no protocolo `file://`, exibir mensagem de erro clara e amigável, orientando o usuário e disponibilizando o fallback interativo via `<input type="file" accept=".json">`.
