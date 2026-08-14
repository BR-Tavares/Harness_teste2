# Plano Arquitetural: F01 (v4)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:02:49Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v4)

---


Aqui está o plano de tarefas arquiteturais gerado com base na especificação fornecida, em estrita conformidade com o **CONSTITUTION.md**.

```markdown
# plan_v4.md — Plano Arquitetural e Decomposição de Tarefas: F01

**Documento de Referência:** spec_v4.md (Requisito F01)
**Agente Responsável:** Agente 2 (Plan Architect)
**Status:** PLANEJADO / PRONTO PARA EXECUÇÃO (Build Runner)

## 🎯 1. Estratégia Arquitetural (Architectural Strategy)

Para atender à especificação de uma SPA *Zero-Dependency* operando sob o protocolo `file://`, a arquitetura será baseada em um único arquivo `status.html` contendo três blocos fundamentais:

1. **Estrutura (HTML5 Semântico):** Um contêiner principal abrigando um cabeçalho (com controles de auto-refresh), uma área de mensagens de erro (para o fallback de CORS) e a tabela de dados (`<table>`, `<thead>`, `<tbody>`).
2. **Apresentação (CSS Embutido):** Bloco `<style>` no `<head>`. Utilização de CSS Variables (Custom Properties) para o esquema de cores (verde, amarelo, vermelho) e tipografia. Layout construído com CSS Flexbox/Grid para garantir responsividade sem media queries complexas.
3. **Comportamento (Vanilla JS Embutido):** Bloco `<script>` no final do `<body>`. A lógica será dividida em funções puras e de manipulação de DOM:
   - `fetchData()`: Encarregada de ler `engine_health.json` via `fetch()`, encapsulada em um bloco `try...catch` para capturar erros de CORS típicos do protocolo `file://`.
   - `renderTable(data)`: Limpa o `<tbody>` e itera sobre o payload JSON, criando elementos `<tr>` e `<td>`.
   - `formatTimestamp(isoString)`: Utiliza a API nativa `Intl.DateTimeFormat` para localização.
   - `toggleAutoRefresh(event)`: Gerencia um `setInterval` baseado no estado de um checkbox no DOM.

## 🚫 2. Limites de Escopo (NON-GOALS)

Para ancorar o Build Runner e prevenir *Scope Creep*, reforçamos os limites estabelecidos na especificação:
1. **NÃO** criar arquivos `.css` ou `.js` separados. Tudo deve residir em `status.html`.
2. **NÃO** utilizar `npm init`, `package.json` ou qualquer ferramenta de build.
3. **NÃO** importar fontes externas ou bibliotecas via CDN (ex: FontAwesome, Tailwind, React).
4. **NÃO** implementar lógica de backend ou mock servers (o teste deve ser feito criando um arquivo `engine_health.json` estático localmente).
5. **NÃO** adicionar botões de ação na tabela (ex: "Restart Engine"). A interface é estritamente *Read-Only*.

---

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

- **ARTIGO 1, Cláusula 2 (Strict Stage Isolation):** Este documento atua exclusivamente como plano de execução. Nenhum código-fonte de implementação foi gerado pelo Agente 2.
- **ARTIGO 1, Cláusula 3:** O Build Runner está instruído a criar/modificar apenas o arquivo `status.html` (e um `engine_health.json` para testes locais), mantendo a pasta `governance/` e contratos de baseline intocados.
- **ARTIGO 3, Cláusula 1 e 2 (Determinismo MoSCoW):** As tarefas foram decompostas mapeando 100% dos requisitos MUST HAVE para a Fase 1 e 2, e os requisitos SHOULD HAVE para a Fase 3 e 4, permitindo o laço de autoafinação.

---

## 📋 4. Decomposição em Sub-issues MoSCoW (Task Breakdown)

O Build Runner deve executar as seguintes tarefas sequencialmente. O PR só será elegível se as Tarefas 1 e 2 forem concluídas com sucesso (100% MUST HAVE).

### 🔴 TAREFA 1: Scaffold Base e Estrutura Visual (MUST HAVE)
**Mapeamento:** MH-01, MH-03, MH-04
**Ação:**
1. Criar o arquivo `status.html`.
2. Configurar a estrutura HTML5 básica.
3. Criar a marcação da tabela com as 4 colunas exigidas: "Nome do Engine", "Status", "Latência (ms)" e "Horário da Coleta".
4. Garantir que o arquivo possa ser aberto diretamente no navegador via duplo-clique (`file://`).
**Critério de Aceite:** O arquivo `status.html` existe, é único, e exibe uma tabela vazia com os cabeçalhos corretos quando aberto no navegador.

### 🔴 TAREFA 2: Integração de Dados e Tratamento de CORS (MUST HAVE)
**Mapeamento:** MH-02, MH-05
**Ação:**
1. Criar um arquivo local `engine_health.json` com dados mockados (apenas para teste do Build Runner).
2. Implementar a tag `<script>` no `status.html` com a função de `fetch` para ler o JSON.
3. Implementar a lógica de renderização para popular o `<tbody>` com os dados lidos.
4. Implementar um bloco `try...catch` robusto. Se o `fetch` falhar (ex: erro de CORS por estar em `file://`), ocultar a tabela e exibir uma `<div>` com uma mensagem de erro clara explicando a restrição de segurança do navegador.
**Critério de Aceite:** A tabela é populada com os dados do JSON. Se o navegador bloquear a leitura local, uma mensagem de erro amigável e diagnóstica é exibida na tela, sem falhar silenciosamente no console.

### 🟡 TAREFA 3: Aprimoramento Visual e Responsividade (SHOULD HAVE)
**Mapeamento:** SH-01, SH-02
**Ação:**
1. Adicionar CSS embutido (`<style>`) utilizando Flexbox ou CSS Grid para o layout principal, garantindo que a tabela não quebre em telas menores (ex: usar `overflow-x: auto` no contêiner da tabela).
2. Implementar lógica no JavaScript para aplicar classes CSS ou estilos inline baseados no valor da coluna `status` (ex: Verde para "Online", Vermelho para "Offline").
**Critério de Aceite:** A página é visualmente agradável, responsiva, e os status dos engines possuem identificação visual por cores.

### 🟡 TAREFA 4: Formatação de Dados e Auto-Refresh (SHOULD HAVE)
**Mapeamento:** SH-03, SH-04
**Ação:**
1. Modificar a função de renderização para passar o `timestamp` ISO 8601 por um formatador de data/hora local (ex: `new Date(timestamp).toLocaleString()`).
2. Adicionar um elemento `<input type="checkbox">` no cabeçalho da página com a label "Atualizar a cada 5 segundos".
3. Implementar a lógica JS para iniciar um `setInterval` de 5000ms que chama a função de `fetch` novamente, ativado/desativado pelo estado do checkbox. O polling só deve iniciar se a primeira leitura for bem-sucedida.
**Critério de Aceite:** As datas estão em formato legível e o usuário pode ativar/desativar a atualização automática da tabela.
```
