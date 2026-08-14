# Especificação Normativa: F01 (v1)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:37:57Z`
- **Status da Especificação:** Normativa / Ativa (v1)

---


# spec_v1.md — Requisito F01: Página de Status dos Engines de IA

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

A presente especificação normativa define o contrato de interface e o comportamento esperado para o artefato **F01 - Página de Status**. O objetivo é estabelecer um *dashboard* de telemetria passiva, materializado em um único arquivo HTML estático (`status.html`), projetado para operar em ambiente de isolamento absoluto (zero-dependency, zero-build).

O artefato atuará como um consumidor de leitura (*read-only consumer*) do contrato de dados estabelecido pelo arquivo `engine_health.json`. A renderização ocorrerá inteiramente no lado do cliente (Client-Side Rendering - CSR) utilizando exclusivamente Vanilla JavaScript, HTML5 e CSS3 nativos. 

**Contract Boundary (Interface de Dados Esperada):**
O artefato pressupõe a existência de um arquivo `engine_health.json` no mesmo diretório relativo, contendo um *array* de objetos com a seguinte topologia semântica mínima:
*   `name` (String): Identificador do engine.
*   `status` (String): Estado atual (ex: "healthy", "degraded", "offline").
*   `latency_ms` (Number): Tempo de resposta em milissegundos.
*   `timestamp` (String/ISO-8601): Horário da última coleta.

O comportamento de rede deve prever a execução via protocolo `file://`, implementando rotinas de *fetch* assíncrono com tratamento de exceções (CORS local ou *File Not Found*), garantindo degradação graciosa (*graceful degradation*) da interface caso o arquivo JSON esteja inacessível.

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir expansão não autorizada de escopo (*scope creep*) e garantir a aderência à arquitetura *zero-build*, os seguintes itens estão expressamente fora do escopo desta implementação:

1.  **Sem Backend ou Servidor de Aplicação:** Nenhuma dependência de servidores HTTP (Node.js, Python, Nginx) para a execução primária.
2.  **Sem Pipeline de Build:** Proibida a utilização de bundlers (Webpack, Vite, Rollup) ou transpiladores (Babel, TypeScript).
3.  **Sem Dependências Externas (Zero-Dependency):** Proibida a importação de bibliotecas ou frameworks via CDN ou NPM (ex: React, Vue, Tailwind, Bootstrap, jQuery). Todo o CSS e JS deve ser *inline* ou contido no próprio arquivo HTML.
4.  **Sem Persistência ou Histórico:** A página não deve calcular médias históricas, plotar gráficos de tendência ou armazenar estados anteriores. A visualização é estritamente *point-in-time* (estado atual refletido no JSON).
5.  **Sem Mutação de Dados:** O artefato não possui permissão de escrita; não deve tentar alterar, limpar ou interagir com o processo que gera o `engine_health.json`.

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

A concepção desta especificação foi auditada contra o `CONSTITUTION.md` do REPLICABLE_HARNESS v6:

*   **ARTIGO 1, §1 (Strict Stage Isolation):** Esta especificação atua puramente como *blueprint* normativo. Nenhum código de implementação HTML/JS é fornecido neste documento.
*   **ARTIGO 2, §1 (Baseline Invariance):** A introdução do `status.html` é aditiva e passiva. Não altera, sobrescreve ou quebra contratos consolidados no `Features_state.md`.
*   **ARTIGO 4, §2 (Anti-Drift Anchoring):** Os limites de escopo (NON-GOALS) foram explicitamente declarados para ancorar o Agente 2 (Plan Architect) e o Build Runner, impedindo a introdução de complexidade acidental (ex: adição de bibliotecas de UI).

---

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz de corte a seguir será utilizada pelo `scripts/eval_moscow.py` para cômputo determinístico de elegibilidade de *merge*.

### 🔴 MUST HAVE (Obrigatório para 100% de aprovação base)
*   **MH-01:** O artefato entregue deve ser um único arquivo nomeado `status.html`.
*   **MH-02:** O arquivo não deve conter nenhuma tag `<link rel="stylesheet">` ou `<script src="...">` apontando para recursos externos (CDNs ou outros arquivos locais).
*   **MH-03:** O script interno deve realizar a leitura assíncrona do arquivo `engine_health.json` localizado no mesmo diretório.
*   **MH-04:** A interface deve renderizar dinamicamente uma tabela HTML contendo exatamente 4 colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
*   **MH-05:** O sistema deve implementar tratamento de erros visível na interface (ex: mensagem de "Arquivo não encontrado ou erro de permissão local") caso o `fetch` do JSON falhe.
*   **MH-06:** A página deve ser capaz de ser aberta e renderizada diretamente pelo navegador através do sistema de arquivos (protocolo `file://`).

### 🟡 SHOULD HAVE (Alvo do laço de autoafinação local - 3 retries)
*   **SH-01:** A tabela deve apresentar formatação visual condicional baseada no valor da coluna "Status" (ex: verde para indicativos de saúde positiva, vermelho/amarelo para falhas ou degradação), utilizando CSS puro.
*   **SH-02:** A interface deve possuir um mecanismo de *auto-refresh* (ex: recarregar os dados do JSON a cada 15 ou 30 segundos) sem necessidade de recarregar a página inteira (`window.location.reload`), atualizando apenas o DOM da tabela.
*   **SH-03:** O design da tabela deve ser responsivo, garantindo legibilidade básica caso a janela do navegador seja redimensionada para larguras menores (ex: uso de `overflow-x: auto` no container da tabela).
*   **SH-04:** O "Horário da Coleta" (timestamp) deve ser formatado via JavaScript para um formato de leitura humana local (ex: `DD/MM/YYYY HH:MM:SS`) em vez de exibir a string ISO crua.
