# Plano de Tarefas Arquiteturais: F01 (v1)

---

## 📑 Metadados de Auditoria (Architect Provenance)
- **Identidade do Arquiteto:** `Agente 2 (Plan Architect)`
- **Data e Horário do Planejamento:** `2024-05-20T10:00:00Z` *(Timestamp simulado da execução)*
- **Especificação Base:** `spec_v1.md` (F01 - Página de Status dos Engines de IA)
- **Status do Plano:** Ativo / Pronto para Build (v1)

---

# plan_v1.md — Plano de Execução: Página de Status dos Engines de IA

## 🏗️ 1. Estratégia Arquitetural (Architectural Strategy)

A arquitetura para o artefato `status.html` baseia-se no padrão **Single-File Component (SFC) nativo**, onde a estrutura (HTML), a apresentação (CSS) e o comportamento (JavaScript) coexistem no mesmo arquivo, sem qualquer etapa de compilação.

**Decisões Técnicas:**
1. **Estrutura (HTML5):** Utilização de tags semânticas (`<header>`, `<main>`, `<table>`, `<tbody>`, `<template>`). Um contêiner de erro dedicado (`<div id="error-container">`) deve existir para exibir falhas de rede ou de leitura.
2. **Apresentação (CSS3):** Bloco `<style>` no `<head>`. O CSS deve incluir um *reset* básico, variáveis CSS (`:root`) para cores de status (verde, amarelo, vermelho), e regras de responsividade utilizando `overflow-x: auto` no contêiner da tabela.
3. **Comportamento (Vanilla JS):** Bloco `<script>` no final do `<body>`. A lógica será encapsulada em um módulo IIFE (Immediately Invoked Function Expression) ou funções assíncronas isoladas para evitar poluição do escopo global. A API `fetch()` será utilizada para ler o `engine_health.json`.
4. **Resiliência ao Protocolo `file://`:** Como navegadores modernos impõem restrições de CORS estritas ao protocolo `file://`, o bloco `catch` da requisição `fetch` deve capturar explicitamente erros do tipo `TypeError: Failed to fetch` e exibir uma mensagem amigável instruindo o usuário sobre a possível causa (arquivo ausente ou bloqueio de CORS local).

---

## 📋 2. Decomposição em Sub-issues MoSCoW (Task Breakdown)

As tarefas a seguir devem ser executadas sequencialmente pelo **Build Runner**. A aprovação do PR depende de 100% de sucesso nas tarefas MUST HAVE.

### 🔴 TAREFA 1: Estrutura Base e Estilização (MUST HAVE + SHOULD HAVE)
**Objetivo:** Criar o arquivo único e estabelecer a interface visual responsiva.
*   **Ação 1.1:** Criar o arquivo `status.html` na raiz do projeto (ou diretório designado). *(Ref: MH-01)*
*   **Ação 1.2:** Implementar o boilerplate HTML5. **NÃO** incluir tags `<link>` ou `<script src="...">` externas. *(Ref: MH-02)*
*   **Ação 1.3:** Adicionar um bloco `<style>` contendo o CSS necessário para a página e para a tabela de 4 colunas (Nome, Status, Latência, Horário). *(Ref: MH-04)*
*   **Ação 1.4:** Envolver a tabela em uma `div` com a regra CSS `overflow-x: auto` para garantir responsividade horizontal. *(Ref: SH-03)*
*   **Ação 1.5:** Criar classes CSS condicionais para os status (ex: `.status-healthy` com cor verde, `.status-degraded` com cor amarela/laranja, `.status-offline` com cor vermelha). *(Ref: SH-01)*

### 🔴 TAREFA 2: Motor de Ingestão de Dados e Tratamento de Erros (MUST HAVE)
**Objetivo:** Implementar a leitura do JSON e a resiliência a falhas.
*   **Ação 2.1:** Adicionar um bloco `<script>` e criar uma função assíncrona `fetchEngineData()`.
*   **Ação 2.2:** Implementar a chamada `fetch('engine_health.json')`. *(Ref: MH-03)*
*   **Ação 2.3:** Implementar um bloco `try/catch`. Em caso de falha (arquivo não encontrado ou erro de CORS no protocolo `file://`), injetar uma mensagem de erro visível no DOM (ex: "Erro ao carregar dados. Verifique se engine_health.json existe ou se há bloqueio de CORS local"). *(Ref: MH-05, MH-06)*

### 🔴 TAREFA 3: Renderização Dinâmica e Formatação (MUST HAVE + SHOULD HAVE)
**Objetivo:** Popular a tabela com os dados lidos e formatá-los adequadamente.
*   **Ação 3.1:** Na função de sucesso do `fetch`, iterar sobre o array de objetos JSON.
*   **Ação 3.2:** Para cada objeto, criar dinamicamente uma linha (`<tr>`) com 4 colunas (`<td>`) correspondentes a Nome, Status, Latência e Horário. *(Ref: MH-04)*
*   **Ação 3.3:** Aplicar a classe CSS condicional (criada na Ação 1.5) à célula ou linha de Status, baseando-se no valor da string `status`. *(Ref: SH-01)*
*   **Ação 3.4:** Interceptar o valor de `timestamp` (ISO-8601) e convertê-lo usando `new Date(timestamp).toLocaleString()` para exibição em formato humano local. *(Ref: SH-04)*
*   **Ação 3.5:** Injetar as linhas geradas no `<tbody>` da tabela, substituindo o conteúdo anterior (limpar o `innerHTML` do tbody antes de injetar).

### 🟡 TAREFA 4: Ciclo de Atualização Automática (SHOULD HAVE)
**Objetivo:** Manter o dashboard atualizado sem recarregar a página.
*   **Ação 4.1:** No final do bloco `<script>`, após a primeira chamada bem-sucedida de `fetchEngineData()`, configurar um `setInterval`.
*   **Ação 4.2:** O `setInterval` deve invocar `fetchEngineData()` a cada 15.000 milissegundos (15 segundos). *(Ref: SH-02)*
*   **Ação 4.3:** Garantir que a atualização via `setInterval` apenas reconstrua o conteúdo do `<tbody>`, sem disparar `window.location.reload()`. *(Ref: SH-02)*

---

## 🚫 3. Limites de Escopo (NON-GOALS)

Para o **Build Runner**, é estritamente proibido:
1.  Criar arquivos adicionais além de `status.html`.
2.  Criar ou modificar o arquivo `engine_health.json` (o script deve apenas assumir que ele existe ou falhar graciosamente).
3.  Utilizar `npm init`, `package.json` ou instalar qualquer dependência.
4.  Adicionar ícones externos (FontAwesome, etc.) ou fontes web (Google Fonts) que exijam requisições de rede para domínios de terceiros.
5.  Modificar qualquer arquivo na pasta `governance/` ou `.github/workflows/`.

---

## 🏛️ 4. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

Este plano foi gerado em estrita conformidade com o `CONSTITUTION.md`:

*   **ARTIGO 1, §2 (Strict Stage Isolation):** Este documento contém apenas o plano arquitetural e a decomposição de tarefas. Nenhum código-fonte HTML/JS funcional foi gerado.
*   **ARTIGO 2, §1 (Baseline Invariance):** As tarefas descritas limitam-se à criação de um novo arquivo isolado (`status.html`), garantindo risco zero de quebra de contratos existentes no `Features_state.md`.
*   **ARTIGO 3, §1 e §2 (Determinism & MoSCoW):** As tarefas foram explicitamente tagueadas com suas respectivas referências MoSCoW (MH-XX, SH-XX) para garantir que o Build Runner foque na aprovação determinística do script `eval_moscow.py`.
*   **ARTIGO 4, §2 (Anti-Drift Anchoring):** A seção de NON-GOALS foi traduzida em restrições acionáveis para o Build Runner, prevenindo *scope creep* durante a implementação.