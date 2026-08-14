# [SUB-ISSUE] #02 — motor-ingestao-resiliencia-cors: F01 (v2)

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
Esta sub-issue foca na implementação da lógica de ingestão de dados via JavaScript *Vanilla* dentro do arquivo `status.html`. O script deve tentar ler o arquivo `engine_health.json` localmente. Para contornar as restrições de segurança de navegadores modernos ao usar o protocolo `file://` (CORS), deve ser implementada uma estratégia híbrida: uma tentativa automática via `fetch` e um *fallback* manual seguro utilizando a `FileReader API` acoplada a um input de arquivo.

## 📊 Critérios MoSCoW

### 🔴 MUST HAVE
- [ ] **MUST-01:** O script interno (encapsulado no HTML) deve implementar a leitura dos dados do arquivo local `engine_health.json` (Ref: MH-02, MH-03).
- [ ] **MUST-02:** A página deve garantir um meio funcional de carregar os dados quando aberta diretamente no navegador via protocolo `file://`, contornando restrições de CORS nativas sem uso de servidores locais (Ref: MH-05).

### 🟡 SHOULD HAVE
- [ ] **SHOULD-01:** Implementar tratamento de erros amigável (*graceful degradation*): caso o `fetch` automático falhe por bloqueio de CORS ou arquivo ausente, exibir uma mensagem explicativa e um elemento `<input type="file" accept=".json">` para upload manual via `FileReader` (Ref: SH-02).
