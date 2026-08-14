# Plano Arquitetural: F01 (v2)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:59:22Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v2)

---


# Plano Arquitetural: F01 (v2)

## 🏛️ 1. Invariantes Constitucionais e Limites de Escopo (INVARIANTS TOUCHED & NON-GOALS)

Para garantir a conformidade estrita com o **CONSTITUTION.md**, este plano arquitetural respeita as seguintes diretrizes:

- **ARTIGO 1 (Separação Estrita):** Este documento não contém código-fonte de implementação. Ele fornece exclusivamente a estratégia arquitetural e a decomposição de tarefas (Sub-issues) para o *Build Runner*.
- **ARTIGO 2 (Inviolabilidade da Linha de Base):** O arquivo `engine_health.json` é estritamente **READ-ONLY**. Nenhuma tarefa instruirá a modificação, renomeação ou alteração de formato deste arquivo.
- **NON-GOALS (Prevenção de Deriva Cognitiva):** 
  - Nenhuma dependência externa (React, Tailwind, etc.) será configurada.
  - Nenhum servidor local (Node, Python HTTP) será utilizado.
  - Nenhum bundler (Webpack, Vite) será inicializado.
  - O artefato final será exclusivamente um arquivo `status.html` contendo HTML, CSS e JS *Vanilla*.

## 📐 2. Estratégia Arquitetural

O principal desafio arquitetural desta especificação é o **MH-05** (leitura de arquivo local via protocolo `file://` contornando restrições de CORS). Navegadores modernos bloqueiam requisições `fetch()` ou `XMLHttpRequest` para arquivos locais por questões de segurança (CORS origin `null`).

Para resolver isso de forma elegante, nativa e sem violar a regra de "zero servidores", a arquitetura adotará uma **Estratégia Híbrida de Ingestão de Dados**:
1. **Tentativa Primária (Automática):** O script tentará usar `fetch('./engine_health.json')`. Isso pode funcionar em navegadores com políticas mais brandas ou se o usuário iniciar o browser com flags específicas (ex: `--allow-file-access-from-files`).
2. **Fallback Resiliente (Manual via File API):** Caso a tentativa primária falhe (capturada via bloco `catch` detectando erro de rede/CORS), a interface acionará o **SH-02** (*graceful degradation*), exibindo uma mensagem amigável e um elemento `<input type="file" accept=".json">`. Isso permite que o usuário selecione o arquivo `engine_health.json` manualmente, concedendo permissão explícita ao navegador para ler o arquivo via `FileReader API`, contornando o CORS de forma 100% nativa e segura.

## 📋 3. Decomposição em Sub-issues MoSCoW

O *Build Runner* deverá executar as seguintes sub-issues sequencialmente. O PR só será elegível para merge se todas as tarefas MUST HAVE forem concluídas.

### 🛠️ Sub-issue 1: Estrutura Base e Estilização (UI/UX)
**Objetivo:** Criar o arquivo único e estabelecer a interface visual responsiva sem dependências.
- **Tarefas:**
  1. Criar o arquivo `status.html` na raiz do projeto (ou diretório designado).
  2. Estruturar o documento HTML5 básico.
  3. Adicionar uma tag `<style>` no `<head>` contendo CSS *Vanilla* para:
     - Reset básico de margens e tipografia limpa (sans-serif).
     - Layout responsivo (uso de CSS Flexbox/Grid ou tabelas com `overflow-x: auto`).
     - Estilização da tabela de dados (bordas, padding, cores de cabeçalho).
  4. Criar a estrutura da tabela no `<body>` com as colunas exatas: "Nome do Engine", "Status", "Latência (ms)" e "Horário da Coleta".
- **Critérios MoSCoW Atendidos:** `MH-01`, `MH-02`, `MH-04`, `SH-03`.

### 🛠️ Sub-issue 2: Motor de Ingestão de Dados e Resiliência CORS
**Objetivo:** Implementar a lógica JavaScript para ler o arquivo JSON local, lidando com as restrições de segurança do navegador.
- **Tarefas:**
  1. Adicionar uma tag `<script>` no final do `<body>`.
  2. Implementar uma função assíncrona para buscar os dados usando `fetch('./engine_health.json')`.
  3. Implementar um bloco `try...catch` para capturar falhas de CORS ou arquivo não encontrado.
  4. Criar uma interface de *Fallback* (Graceful Degradation): Se o `fetch` falhar, injetar no DOM uma mensagem de erro amigável explicando o bloqueio de CORS e exibir um `<input type="file">`.
  5. Implementar um `FileReader` acoplado ao `<input type="file">` para ler o conteúdo do JSON caso o usuário faça o upload manual do arquivo local.
- **Critérios MoSCoW Atendidos:** `MH-03`, `MH-05`, `SH-02`.

### 🛠️ Sub-issue 3: Renderização Dinâmica e Formatação de Dados
**Objetivo:** Processar o JSON carregado (seja via fetch ou FileReader) e injetar os dados formatados na tabela HTML.
- **Tarefas:**
  1. Criar uma função de renderização que recebe o objeto JSON parseado e limpa o corpo da tabela (`<tbody>`).
  2. Iterar sobre os dados dos *engines* e criar dinamicamente as linhas (`<tr>`) e células (`<td>`).
  3. **Formatação de Data:** Converter o timestamp bruto do JSON para uma string legível (ex: `DD/MM/YYYY HH:MM:SS`) usando o objeto `Date` nativo do JavaScript.
  4. **Feedback Visual:** Adicionar lógica condicional para aplicar classes CSS ou estilos *inline* baseados no valor do Status (ex: cor verde para "healthy"/"online", vermelho para "unhealthy"/"offline").
- **Critérios MoSCoW Atendidos:** `SH-01`, `SH-04`.

**Instrução para o Build Runner:** Inicie a implementação pela Sub-issue 1. Lembre-se de que o arquivo `status.html` deve conter todo o código (HTML, CSS e JS) em si mesmo. Não crie arquivos `.css` ou `.js` separados.
