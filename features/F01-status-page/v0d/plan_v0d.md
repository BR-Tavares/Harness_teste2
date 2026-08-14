Aqui está o plano de tarefas arquiteturais gerado com base na especificação fornecida, respeitando estritamente as regras constitucionais do REPLICABLE_HARNESS v6.

---

# Plano de Tarefas Arquiteturais: F01 (v0d)

## 📑 Metadados de Auditoria (Architect Provenance)
- **Identidade do Arquiteto:** `Agente 2 (Plan Architect)`
- **Data e Horário do Planejamento:** `2026-08-14T14:38:00Z` *(Simulado)*
- **Especificação Base:** `spec_v0d.md` (F01 — Página de Status dos Engines de IA)
- **Status do Plano:** Ativo / Pronto para Build

---

## 🏗️ 1. Estratégia Arquitetural (Single-File Component)

A arquitetura exigida para a F01 é o padrão **Single-File Component (Vanilla)**. O Build Runner deverá concentrar toda a marcação (HTML), apresentação (CSS) e comportamento (JavaScript) em um único arquivo de saída (`status.html`). 

A principal complexidade arquitetural reside na operação sob o protocolo `file://`. Navegadores modernos (como Chrome e Firefox) aplicam políticas estritas de CORS que frequentemente bloqueiam requisições `fetch()` para arquivos locais. Portanto, a arquitetura do script deve priorizar a **degradação graciosa**: o bloco `try/catch` da requisição deve ser capaz de identificar falhas de rede/CORS e injetar no DOM uma mensagem de erro instrutiva, garantindo que a interface não quebre silenciosamente (White Screen of Death).

---

## 🚫 2. Invariantes e Limites (Anti-Drift Anchoring)

Para garantir o alinhamento com a Constituição (ARTIGO 4), os seguintes limites são impostos ao Build Runner durante a execução deste plano:

- **INVARIANTS TOUCHED:**
  - **ARTIGO 1.3:** O Build Runner deve limitar suas alterações exclusivamente à criação/edição do arquivo `status.html`. É terminantemente proibido alterar arquivos em `governance/` ou contratos de baseline.
  - **ARTIGO 3.1:** A aprovação do PR exigirá 100% de atendimento aos requisitos MUST HAVE (MH).
- **NON-GOALS (O que NÃO fazer):**
  - Não instanciar servidores locais (ex: `python -m http.server` ou `Live Server`) via código ou scripts de automação para contornar o CORS. O arquivo deve lidar com a restrição via UI.
  - Não importar fontes externas, ícones (ex: FontAwesome) ou bibliotecas (ex: React, Tailwind) via CDN. Tudo deve ser Vanilla e nativo.
  - Não criar arquivos separados para `.css` ou `.js`.

---

## 📋 3. Decomposição de Tarefas (Sub-issues MoSCoW)

As tarefas abaixo devem ser executadas pelo Build Runner (Antigravity Desktop). Elas estão organizadas em ordem lógica de implementação.

### 🛠️ Task 1: Estrutura Base e Estilização (Skeleton & Styling)
**Objetivo:** Criar o arquivo único e estabelecer o layout responsivo base.
- **[MH-01]** Criar o arquivo `status.html` na raiz do projeto (ou diretório designado para a feature).
- **[MH-02]** Estruturar o documento com HTML5 semântico, incluindo as tags `<style>` e `<script>` vazias/iniciais. Nenhuma tag `<link>` ou `<script src="...">` externa deve ser incluída.
- **[SH-03]** No bloco `<style>`, implementar CSS responsivo. Criar uma classe para o container da tabela que utilize `overflow-x: auto` para evitar quebra de layout em telas pequenas.

### ⚙️ Task 2: Motor de Ingestão de Dados e Resiliência (Data Fetching)
**Objetivo:** Implementar a lógica de leitura do JSON e o tratamento de erros para o protocolo `file://`.
- **[MH-03]** No bloco `<script>`, implementar uma função assíncrona que utilize a API `fetch('./engine_health.json')` para ler os dados.
- **[MH-05]** Garantir que os caminhos utilizados sejam relativos (`./`) para suportar a execução direta via duplo-clique (protocolo `file://`).
- **[MH-06]** Envolver a chamada `fetch` em um bloco `try/catch`. No bloco `catch` (ou se `response.ok` for falso), selecionar o container principal no DOM e injetar uma mensagem de erro amigável explicando que o navegador pode ter bloqueado a leitura do arquivo local por questões de segurança (CORS).

### 🧩 Task 3: Hidratação do DOM e Formatação (DOM Hydration)
**Objetivo:** Renderizar os dados consumidos na interface de forma legível e visualmente indicativa.
- **[MH-04]** Criar a lógica JavaScript para iterar sobre o JSON retornado e construir dinamicamente as linhas (`<tr>`) de uma tabela contendo exatamente 4 colunas: *Nome do Engine*, *Status*, *Latência (ms)* e *Horário da Coleta*.
- **[SH-01]** Durante a construção da linha da tabela, avaliar o valor do "Status". Injetar classes CSS ou estilos inline para criar badges visuais (ex: fundo verde/texto branco para "Online", fundo vermelho/texto branco para "Offline").
- **[SH-02]** Interceptar o valor do "Horário da Coleta" (timestamp) e convertê-lo usando `Intl.DateTimeFormat` (ou `Date.toLocaleString()`) para exibir a data e hora no fuso horário local do usuário antes de injetar no DOM.

### 🔄 Task 4: Interatividade (User Controls)
**Objetivo:** Permitir a atualização dos dados sem recarregar o contexto da página.
- **[SH-04]** Adicionar um elemento `<button>` no HTML (ex: "Atualizar Dados"). Adicionar um `eventListener` a este botão que chame novamente a função de ingestão de dados (Task 2) e limpe/re-hidrate o corpo da tabela (`<tbody>`) com os dados mais recentes, sem disparar um *page reload*.