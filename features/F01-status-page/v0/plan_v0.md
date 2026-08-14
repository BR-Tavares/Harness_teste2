Aqui está o plano de tarefas arquiteturais (`plan_v0.md`) gerado com base na especificação fornecida, respeitando estritamente as regras constitucionais de governança.

---

# Plano Arquitetural: F01 (v0)

## 📑 Metadados de Auditoria (Architect Provenance)
- **Identidade do Arquiteto:** `Agente 2 (Plan Architect) - REPLICABLE_HARNESS v6`
- **Data e Horário do Planejamento:** `2026-08-14T14:35:00Z` (Simulado)
- **Especificação Base:** `spec_v0.md` (F01: Engine Health Status Page)
- **Status do Plano:** Ativo / Pronto para Build

---

# plan_v0.md — F01: Engine Health Status Page

## 🏗️ 1. Estratégia Arquitetural

A implementação seguirá uma abordagem **Monolítica e Zero-Dependency**. O artefato final será um único arquivo `status.html` que encapsulará a estrutura (HTML5), a apresentação (CSS embutido) e o comportamento (Vanilla JavaScript). 

O fluxo de dados será estritamente unidirecional (leitura):
1. **Tentativa Primária:** O script tentará carregar `engine_health.json` via API `fetch()`.
2. **Fallback de Resiliência:** Se a requisição falhar (comportamento esperado ao abrir via protocolo `file://` devido a políticas de CORS do navegador), a interface exibirá um `<input type="file">` para que o usuário selecione o arquivo localmente. O arquivo será lido usando a API `FileReader`.
3. **Renderização:** Os dados (seja via `fetch` ou `FileReader`) serão passados para uma função de renderização que construirá dinamicamente o DOM da tabela, aplicando formatação e estilização condicional.

---

## 📋 2. Decomposição em Sub-issues (MoSCoW)

As tarefas abaixo devem ser executadas sequencialmente pelo **Build Runner**. Cada tarefa mapeia diretamente para os critérios de aceitação da especificação.

### 🛠️ Sub-issue 1: Fundação Monolítica e Estrutura Base
**Mapeamento:** [M1], [M2], [S3]
- **Ação 1.1:** Criar o arquivo `status.html` na raiz do projeto (ou diretório designado para a UI).
- **Ação 1.2:** Configurar o boilerplate HTML5 sem nenhuma tag `<link>` ou `<script>` externa.
- **Ação 1.3:** Criar um bloco `<style>` no `<head>` contendo o CSS base: tipografia sans-serif, layout responsivo básico, e estilos estruturais para a tabela (bordas, padding, alinhamento).
- **Ação 1.4:** Criar a estrutura HTML estática inicial: um cabeçalho (título da página), um container para mensagens/fallback, e a estrutura vazia da tabela (`<table>`, `<thead>` com as colunas: Nome, Status, Latência, Última Atualização, e um `<tbody>` vazio com id `table-body`).

### 🛠️ Sub-issue 2: Motor de Ingestão de Dados e Resiliência `file://`
**Mapeamento:** [M3], [M5]
- **Ação 2.1:** Criar um bloco `<script>` no final do `<body>`.
- **Ação 2.2:** Implementar a função assíncrona `loadData()` que executa um `fetch('engine_health.json')`.
- **Ação 2.3:** Implementar o bloco `catch` para capturar erros de rede/CORS.
- **Ação 2.4:** No caso de erro, injetar dinamicamente (ou exibir) um `<input type="file" id="jsonFileInput" accept=".json">` na interface, acompanhado de uma mensagem instruindo o usuário a carregar o arquivo manualmente.
- **Ação 2.5:** Adicionar um `EventListener` ao input de arquivo que utilize a API `FileReader` para ler o conteúdo, fazer o `JSON.parse()` e repassar o payload para a função de renderização.

### 🛠️ Sub-issue 3: Renderização Dinâmica e Formatação
**Mapeamento:** [M4], [S1], [S2]
- **Ação 3.1:** Implementar a função `renderTable(data)` que itera sobre o array de engines recebido.
- **Ação 3.2:** Para cada engine, criar uma `<tr>` e as respectivas `<td>`s.
- **Ação 3.3 (Formatação):** Concatenar " ms" ao valor de latência. Converter o timestamp de coleta usando `new Date(timestamp).toLocaleString()` para legibilidade.
- **Ação 3.4 (Indicadores Visuais):** Adicionar lógica condicional que injeta classes CSS específicas na linha ou na célula de status (ex: `.status-healthy` { color: green }, `.status-offline` { color: red }) dependendo do valor do status.
- **Ação 3.5:** Injetar as linhas geradas no `<tbody>` da tabela, limpando qualquer conteúdo anterior.

### 🛠️ Sub-issue 4: Interatividade e Refinamento (Autoafinação)
**Mapeamento:** [S4]
- **Ação 4.1:** Adicionar atributos de dados (ex: `data-sort`) aos elementos `<th>` do cabeçalho.
- **Ação 4.2:** Implementar um `EventListener` de clique nos cabeçalhos para acionar a ordenação.
- **Ação 4.3:** Criar a lógica de ordenação no array de dados em memória (suportando ordenação alfabética para Nome/Status e numérica para Latência/Data), alternando entre ascendente e descendente.
- **Ação 4.4:** Re-chamar a função `renderTable(data)` após a ordenação para atualizar a view.

---

## 🚦 3. Checkpoints de Validação (Validation Agent)

O Validation Agent utilizará os seguintes testes para auditar a entrega:
1. **Auditoria de Arquivo Único:** Verificar se apenas `status.html` foi criado/modificado.
2. **Auditoria de Dependências:** Fazer parse do HTML e garantir a ausência de `src=` ou `href=` apontando para domínios externos ou arquivos locais (exceto o fetch do JSON).
3. **Teste de Fallback:** Simular a abertura do arquivo sem um servidor web (bloqueando o fetch) e verificar se o `<input type="file">` se torna visível e funcional.
4. **Teste de Renderização:** Injetar um JSON mockado via FileReader e verificar se o DOM gera as tags `<tr>` e `<td>` corretamente, com as cores e formatações exigidas.

---

## 🚫 4. Invariantes Constitucionais e Limites de Escopo

**INVARIANTS TOUCHED:**
- **ARTIGO 1, Regra 2 (Strict Stage Isolation):** Este documento atua exclusivamente como plano de execução. Nenhum código-fonte foi gerado. As tarefas foram delegadas ao Build Runner.
- **ARTIGO 2, Regra 1 (Baseline Invariance):** O plano garante que o arquivo `engine_health.json` será tratado estritamente como *read-only*. Nenhuma rotina de escrita ou alteração de baseline foi planejada.
- **ARTIGO 3, Regra 2 (Laço de Autoafinação):** A Sub-issue 4 e partes da Sub-issue 3 foram isoladas para permitir que o Build Runner utilize seus retries locais para refinar os requisitos SHOULD HAVE (ordenação e UI).

**NON-GOALS (Limites de Escopo):**
- Não configurar nenhum servidor local (ex: `python -m http.server` ou `npm run serve`). O sistema deve funcionar via duplo-clique no arquivo (`file://`).
- Não utilizar Webpack, Babel ou qualquer ferramenta de build. O código escrito no `status.html` deve ser o código final executado pelo browser.
- Não criar arquivos `.css` ou `.js` separados. Tudo deve residir dentro de `status.html`.