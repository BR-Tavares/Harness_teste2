# Plano Arquitetural: F01 (v3)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T15:06:50Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v3)

---


# Plano de Tarefas Arquiteturais: F01 (v3)

## 🏗️ 1. Estratégia Arquitetural (Architectural Strategy)

A arquitetura para este requisito baseia-se no padrão **Single-Page Monolith (Zero-Build)**. O sistema será composto por um único arquivo `status.html` que encapsula sua própria estrutura (HTML), apresentação (CSS) e comportamento (JavaScript). 

**Decisões Arquiteturais Críticas:**
1. **Isolamento de Recursos:** Nenhuma requisição externa (HTTP/HTTPS) será feita para buscar fontes, estilos ou scripts. Tudo deve ser *inline* ou contido em blocos `<style>` e `<script>` no próprio arquivo.
2. **Ingestão de Dados via Fetch API:** O JavaScript utilizará a API nativa `fetch('./engine_health.json')`. 
3. **Resiliência ao Protocolo `file://`:** Navegadores baseados em Chromium possuem políticas de segurança estritas (CORS) que frequentemente bloqueiam requisições `fetch` para arquivos locais via `file://`. A arquitetura exige que a lógica de ingestão seja encapsulada em um bloco `try...catch`, interceptando exceções de rede (ex: `TypeError: Failed to fetch`) e manipulando o DOM para exibir um aviso amigável, garantindo a degradação graciosa (Graceful Degradation).

## 📋 2. Decomposição de Tarefas (MoSCoW Sub-issues)

O Build Runner deve executar as seguintes tarefas sequencialmente. O sucesso do PR depende de 100% de conclusão das tarefas MUST HAVE.

### 🔴 TAREFA 1: Estrutura Base e Isolamento (MUST HAVE)
**Objetivo:** Criar o artefato monolítico e definir a estrutura da interface.
- **Passos:**
  1. Criar o arquivo `status.html` no diretório raiz (ou no diretório designado para artefatos estáticos, onde `engine_health.json` residirá).
  2. Configurar o boilerplate HTML5 padrão (lang, meta charset, viewport).
  3. Garantir que não existam tags `<link rel="stylesheet">` ou `<script src="...">` apontando para URLs externas.
  4. Criar a estrutura de uma tabela HTML (`<table>`, `<thead>`, `<tbody>`) com as colunas exatas: **Nome**, **Status**, **Latência (ms)** e **Horário**.
- **Critérios Mapeados:** `MH-01`, `MH-02`, `MH-04`

### 🔴 TAREFA 2: Motor de Ingestão e Renderização (MUST HAVE)
**Objetivo:** Implementar a lógica JavaScript nativa para leitura e exibição dos dados.
- **Passos:**
  1. Criar um bloco `<script>` no final do `<body>`.
  2. Implementar uma função assíncrona que execute `fetch('engine_health.json')`.
  3. Fazer o parse da resposta para JSON.
  4. Iterar sobre o array/objeto de engines retornado.
  5. Para cada engine, criar dinamicamente uma linha (`<tr>`) e injetar as células (`<td>`) correspondentes no `<tbody>` da tabela criada na Tarefa 1.
  6. Validar a execução abrindo o arquivo via `file://` no navegador.
- **Critérios Mapeados:** `MH-03`, `MH-05`

### 🟡 TAREFA 3: Resiliência e UX/UI (SHOULD HAVE)
**Objetivo:** Aplicar tratamento de erros para restrições locais e melhorar a legibilidade. *(Alvo do laço de autoafinação de 3 retries)*.
- **Passos:**
  1. **Tratamento de Erro (CORS):** Envolver a chamada `fetch` em um `try...catch`. Se a requisição falhar (ou `!response.ok`), ocultar a tabela e injetar no DOM uma mensagem de erro clara (ex: *"Acesso ao arquivo JSON bloqueado pelas políticas de segurança do navegador para o protocolo file://. Por favor, utilize um servidor local simples ou ajuste as flags do navegador."*).
  2. **Estilização Semântica:** Adicionar um bloco `<style>`. Criar classes CSS para colorir o texto ou o fundo da célula de Status (ex: `.status-online { color: green; }`, `.status-offline { color: red; }`). Aplicar essas classes dinamicamente via JS durante a renderização.
  3. **Formatação de Data:** No JS, interceptar o valor de "Horário", instanciar um objeto `Date` e formatá-lo para uma string legível (ex: `DD/MM/YYYY HH:MM:SS` usando `Intl.DateTimeFormat` ou métodos nativos do objeto Date) antes de injetar na tabela.
- **Critérios Mapeados:** `SH-01`, `SH-02`, `SH-03`

### 🔵 TAREFA 4: Aprimoramentos Opcionais (COULD HAVE)
**Objetivo:** Adicionar funcionalidades de conveniência se o tempo de build permitir.
- **Passos:**
  1. **Dark Mode:** No bloco `<style>`, adicionar a media query `@media (prefers-color-scheme: dark)` e definir variáveis CSS ou regras de inversão de cores (fundo escuro, texto claro, bordas ajustadas).
  2. **Botão de Refresh:** Adicionar um elemento `<button id="refreshBtn">Atualizar</button>` acima da tabela. No JS, adicionar um `EventListener` de clique que limpe o `<tbody>` e chame novamente a função de ingestão (Tarefa 2).
- **Critérios Mapeados:** `CH-01`, `CH-02`

---

## 🚫 3. Limites de Escopo (NON-GOALS)

Para evitar *scope creep* e manter a conformidade com a especificação, o Build Runner **NÃO DEVE**:
1. Instalar dependências via `npm`, `yarn` ou `pip`.
2. Criar arquivos separados para `.css` ou `.js`.
3. Implementar lógicas de ordenação ao clicar nos cabeçalhos da tabela.
4. Implementar paginação ou barra de busca.
5. Configurar qualquer tipo de servidor web (ex: `http-server`, `express`) nos scripts do repositório para contornar o CORS; o erro deve ser tratado no frontend.

---

## 🏛️ 4. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

Este plano foi gerado sob a estrita observância do `CONSTITUTION.md`:
*   **ARTIGO 1, Cláusula 2 (Strict Stage Isolation):** Como Agente 2, não gerei nenhum código-fonte HTML, CSS ou JS. Forneci apenas a decomposição arquitetural e o roteiro de execução.
*   **ARTIGO 2, Cláusula 1 (Baseline Invariance):** Nenhuma instrução neste plano orienta a modificação da pasta `governance/` ou do arquivo `Features_state.md`.
*   **ARTIGO 3, Cláusula 1 e 2 (Determinismo):** As tarefas estão estritamente mapeadas para a matriz MoSCoW da `spec_v3.md`, permitindo a avaliação determinística pelo script `eval_moscow.py` e habilitando o laço de retries para as tarefas SHOULD HAVE.
*   **ARTIGO 4, Cláusula 2 (Anti-Drift Anchoring):** As seções `INVARIANTS TOUCHED` e `NON-GOALS` estão explicitamente declaradas neste artefato.
