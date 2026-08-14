# Especificação Normativa: F01 (v3)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T15:06:50Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v3)

---


# Especificação Normativa Executável (`spec_v3.md`)
**ID do Requisito:** F01 — Página de Status
**Agente Responsável:** Agente 1 (Spec Compiler)
**Status:** COMPILADO / PRONTO PARA ARQUITETURA (Agente 2)

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

O presente documento estabelece o contrato normativo para a implementação da **Página de Status de Saúde dos Engines de IA** (Requisito F01). A fronteira de escopo define a criação de um artefato estático, monolítico (arquivo único HTML), projetado para operar de forma autônoma e determinística diretamente do sistema de arquivos local (`file://`), sem a necessidade de um servidor web intermediário ou pipeline de compilação.

**Vetor de Estado e Ingestão de Dados:**
A aplicação atuará como um visualizador passivo (*read-only viewer*). O vetor de estado será hidratado exclusivamente através da leitura do artefato `engine_health.json`, gerado assincronamente pelo processo de *healthcheck* do harness. 

**Contrato de Interface (UI/UX):**
A interface deve renderizar uma matriz de dados (tabela) contendo as seguintes dimensões de telemetria para cada engine:
1. Identificador do Engine (Nome)
2. Estado Operacional (Status)
3. Latência de Resposta (em milissegundos)
4. Timestamp da Coleta (Horário)

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir expansão não autorizada de escopo (*scope creep*) e garantir a aderência estrita à arquitetura *zero-build*, os seguintes itens estão **expressamente excluídos** desta especificação:

1. **Sem Backend ou Servidor Local:** A solução não deve requerer Node.js, Python HTTP Server, Nginx ou qualquer outro daemon para ser visualizada.
2. **Sem Dependências Externas (Zero-Dependency):** É proibida a importação de bibliotecas de terceiros (ex: React, Vue, jQuery) ou frameworks CSS externos via CDN (ex: Bootstrap, Tailwind). Todo o comportamento (JS) e estilização (CSS) deve ser nativo (*Vanilla*) e encapsulado no próprio arquivo HTML.
3. **Sem Pipeline de Build:** O artefato não passará por transpiladores, bundlers ou minificadores (ex: Webpack, Vite, Babel).
4. **Sem Persistência Histórica:** A página exibirá apenas o estado atual contido no JSON; não haverá renderização de gráficos de série temporal ou armazenamento de histórico no *Local Storage*.

---

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

Esta especificação foi compilada sob a estrita observância do `CONSTITUTION.md`:

*   **ARTIGO 1, Cláusula 1 (Strict Stage Isolation):** Este documento não contém código de implementação ou planos de execução. Define exclusivamente o *o quê* e as restrições de contorno.
*   **ARTIGO 2, Cláusula 1 e 2 (Baseline Invariance):** A introdução deste artefato HTML é estritamente aditiva e não modifica, sobrescreve ou quebra contratos preexistentes no `Features_state.md`.
*   **ARTIGO 3, Cláusula 1 (Determinismo e Matriz MoSCoW):** Os critérios de aceitação abaixo são binários e auditáveis, servindo como base determinística para o cálculo de score pelo `scripts/eval_moscow.py`.
*   **ARTIGO 4, Cláusula 2 (Anti-Drift Anchoring):** As seções obrigatórias e a declaração explícita de *NON-GOALS* garantem o isolamento cognitivo para os agentes subsequentes.

---

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz a seguir define os critérios de validação determinística para o *Build Runner* e o *Validation Agent*.

### 🔴 MUST HAVE (Obrigatório - 100% para elegibilidade de Merge)
- [ ] **MH-01:** O entregável deve ser um único arquivo nomeado `status.html`.
- [ ] **MH-02:** O arquivo deve conter HTML, CSS e JavaScript nativos, sem nenhuma tag `<link>` ou `<script>` apontando para recursos externos na internet.
- [ ] **MH-03:** O script interno deve realizar a leitura do arquivo local `engine_health.json` (assumindo que esteja no mesmo diretório).
- [ ] **MH-04:** A interface deve renderizar uma tabela HTML contendo exatamente as 4 colunas especificadas: Nome, Status, Latência (ms) e Horário.
- [ ] **MH-05:** O arquivo deve ser capaz de ser aberto e executado com sucesso diretamente via protocolo `file://` em um navegador moderno.

### 🟡 SHOULD HAVE (Recomendado - Alvo do laço de autoafinação de 3 retries)
- [ ] **SH-01:** Implementar tratamento de erros resiliente (Graceful Degradation). Caso o navegador bloqueie a leitura do JSON via protocolo `file://` devido a políticas de CORS estritas, a interface deve exibir uma mensagem de erro clara e amigável orientando o usuário sobre a restrição.
- [ ] **SH-02:** Aplicar estilização CSS semântica para indicar a saúde do engine (ex: verde para status saudável/online, vermelho para falha/offline).
- [ ] **SH-03:** Formatar o "Horário da coleta" para um padrão de leitura humano (ex: `DD/MM/YYYY HH:MM:SS`), caso o JSON forneça um timestamp bruto (ISO 8601 ou Epoch).

### 🔵 COULD HAVE (Desejável - Se o tempo e a complexidade permitirem)
- [ ] **CH-01:** Suporte a *Dark Mode* automático utilizando a *media query* CSS `@media (prefers-color-scheme: dark)`.
- [ ] **CH-02:** Um botão de "Atualizar" na interface para recarregar os dados do JSON sem precisar dar *refresh* na página inteira.

### ⚪ WON'T HAVE (Descartado para esta iteração)
- [ ] **WH-01:** Qualquer forma de paginação, ordenação dinâmica de colunas ou filtragem complexa na tabela.
- [ ] **WH-02:** Alertas sonoros ou notificações push em caso de queda de um engine.
