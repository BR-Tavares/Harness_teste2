# Plano Arquitetural: F01 (v5)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:08:23Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1.0`
- **Status do Artefato:** Normativo / Ativo (v5)

---


# Plano de Tarefas Arquiteturais: F01 (v5)

## 🎯 1. Estratégia Arquitetural e Resolução de Restrições

O desafio central desta implementação reside na intersecção entre o requisito de operação via protocolo `file://` (Zero-Server) e a leitura do arquivo `engine_health.json`. Navegadores modernos (Chrome, Firefox, Edge) impõem políticas estritas de CORS (Cross-Origin Resource Sharing) que bloqueiam requisições `fetch()` ou `XMLHttpRequest` para arquivos locais no sistema de arquivos.

Para satisfazer os critérios **MH-02**, **MH-03** e **SH-01** sem violar a regra de "Zero-Build" e "Zero-Server", a arquitetura adotará o padrão **Fetch with FileReader Fallback (Degradação Graciosa Ativa)**:

1. **Tentativa Primária (Auto-Hydration):** O script tentará executar um `fetch('./engine_health.json')`. Em ambientes com políticas de segurança relaxadas ou extensões específicas, isso funcionará e a tabela será populada automaticamente.
2. **Degradação Graciosa (CORS Blocked):** Se o `fetch` falhar (comportamento esperado na maioria dos navegadores modernos via `file://`), o bloco `catch` será acionado.
3. **Fallback Interativo (FileReader API):** A interface exibirá a mensagem de erro amigável (SH-01) e revelará um componente `<input type="file" accept=".json">`. Isso permitirá que o usuário selecione o arquivo `engine_health.json` localmente. A API `FileReader` lerá o conteúdo em memória (sem restrições de CORS) e acionará a mesma função de renderização da tabela.

Toda a lógica, marcação e estilização serão encapsuladas em um único arquivo `status.html`, utilizando *Vanilla JavaScript* e *CSS puro* com *System Fonts*.

## 📋 2. Decomposição em Sub-issues (Task Breakdown)

As tarefas abaixo devem ser executadas sequencialmente pelo *Build Runner*.

### 🛠️ Task 1: Scaffold do Arquivo Único e Estilização Base (UI/UX)
**Objetivo:** Criar a fundação do arquivo `status.html` com a estrutura HTML5, CSS embutido e a tabela vazia.
- **Ações:**
  - Criar o arquivo `status.html`.
  - Adicionar a tag `<style>` no `<head>`.
  - Implementar CSS responsivo utilizando *System Fonts* (ex: `font-family: system-ui, -apple-system, sans-serif;`).
  - Desenhar a estrutura da `<table>` com o cabeçalho (`<thead>`) contendo as 4 colunas exigidas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
  - Criar classes CSS semânticas para o status (ex: `.status-online` com cor verde, `.status-offline` com cor vermelha).
  - Criar um contêiner de aviso/erro (inicialmente oculto) para a degradação graciosa.
- **Critérios MoSCoW Atendidos:** MH-01, MH-04, MH-05, SH-02, SH-03.

### 🛠️ Task 2: Lógica de Hidratação de Dados (Core JS)
**Objetivo:** Implementar a função JavaScript responsável por receber o payload JSON e injetar as linhas na tabela.
- **Ações:**
  - Adicionar a tag `<script>` no final do `<body>`.
  - Criar a função `renderTable(data)` que itera sobre o array de engines.
  - Para cada engine, criar uma `<tr>` e preencher as `<td>` correspondentes.
  - Aplicar dinamicamente as classes CSS semânticas criadas na Task 1 baseadas no valor do campo "Status" (ex: se "Online", aplicar `.status-online`).
  - Garantir que o DOM seja manipulado de forma segura (ex: usando `textContent` para evitar XSS, mesmo sendo um arquivo local).
- **Critérios MoSCoW Atendidos:** MH-01, MH-04, SH-02.

### 🛠️ Task 3: Motor de Ingestão e Degradação Graciosa (CORS Fallback)
**Objetivo:** Implementar a leitura do arquivo `engine_health.json` lidando com as restrições do protocolo `file://`.
- **Ações:**
  - Implementar a função de inicialização que executa `fetch('./engine_health.json')`.
  - No bloco `then()`, passar o JSON parseado para `renderTable(data)`.
  - No bloco `catch()`, capturar o erro de CORS/Network.
  - Ao capturar o erro, exibir a mensagem amigável na UI informando sobre o bloqueio de segurança do navegador (Degradação Graciosa).
  - Exibir o elemento `<input type="file" id="fileInput" accept=".json">` (Fallback).
  - Adicionar um `EventListener` no `fileInput` utilizando a `FileReader API` (`readAsText`). No evento `onload` do leitor, fazer o parse do JSON e chamar `renderTable(data)`, ocultando a mensagem de erro em seguida.
- **Critérios MoSCoW Atendidos:** MH-02, MH-03, SH-01.

---

## 🗺️ 3. Matriz de Rastreabilidade MoSCoW

| ID | Requisito | Task Responsável | Estratégia de Validação |
| :--- | :--- | :--- | :--- |
| **MH-01** | Arquivo único (`status.html`) com HTML/CSS/JS | Task 1, 2, 3 | Inspeção estática do artefato gerado. |
| **MH-02** | Funcionar via protocolo `file://` | Task 3 | Execução local sem servidor web. |
| **MH-03** | Ler/processar `engine_health.json` | Task 3 | Validação do `fetch` e do fallback `FileReader`. |
| **MH-04** | Tabela com 4 colunas específicas | Task 1, 2 | Inspeção visual/DOM da tabela renderizada. |
| **MH-05** | Zero requisições de rede externas | Task 1 | Análise da aba Network do DevTools (vazia). |
| **SH-01** | Degradação Graciosa (Erro amigável) | Task 3 | Forçar falha do `fetch` e verificar UI de erro/fallback. |
| **SH-02** | Feedback Visual Semântico (Cores) | Task 1, 2 | Verificar classes CSS aplicadas conforme o status. |
| **SH-03** | Design responsivo e System Fonts | Task 1 | Redimensionamento de janela e inspeção de CSS. |

---

## 🏛️ 4. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

- **ARTIGO 1 — Separação Estrita de Fases e Papéis:** Este plano não contém código-fonte. Ele fornece a arquitetura e a decomposição em tarefas para o *Build Runner*.
- **ARTIGO 2 — Inviolabilidade da Linha de Base:** Nenhuma modificação será feita em arquivos fora do escopo de `status.html`. O arquivo `engine_health.json` será tratado como *Read-Only*.
- **ARTIGO 4 — Prevenção de Deriva Cognitiva:** 
  - **NON-GOALS Reforçados:** O plano proíbe explicitamente a criação de servidores locais, uso de bundlers, importação de bibliotecas externas via CDN e qualquer tentativa de escrita no arquivo JSON. A solução de fallback via `FileReader` garante o cumprimento do requisito de leitura local sem violar a restrição de "Zero-Server".
