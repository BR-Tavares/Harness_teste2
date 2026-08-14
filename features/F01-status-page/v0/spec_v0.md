# Especificação Normativa: F01 (v0)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:33:50Z`
- **Status da Especificação:** Normativa / Ativa (v0)

---


# spec_v0.md — F01: Engine Health Status Page

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

O presente documento estabelece a especificação normativa para o **Requisito F01**, que define a construção de uma interface de monitoramento de saúde (Status Page) para os engines de IA do REPLICABLE_HARNESS. 

O artefato resultante deve ser um arquivo HTML monolítico (`status.html`), operando sob um paradigma de **Zero-Dependency** e **Zero-Build**. O contrato de interface (Contract Boundary) estipula que a página atuará como um consumidor passivo (read-only) do artefato de dados `engine_health.json`. A renderização do DOM deve ser executada integralmente via Vanilla JavaScript, processando o payload JSON para instanciar uma tabela de dados contendo as métricas de telemetria: Nome do Engine, Status, Latência (ms) e Horário da Coleta.

Para satisfazer a restrição arquitetural de execução direta via sistema de arquivos (protocolo `file://`), a implementação deve prever o bloqueio de CORS inerente a requisições `fetch()` locais em navegadores modernos, implementando um mecanismo de fallback determinístico (ex: input de arquivo local) caso a leitura automática falhe.

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir a expansão não autorizada de escopo (*scope creep*) e garantir a aderência estrita à arquitetura proposta, os seguintes itens estão expressamente fora do escopo:

1. **Sem Backend ou Roteamento:** Nenhuma infraestrutura de servidor (Node.js, Python, etc.) ou roteamento de API será provisionada.
2. **Sem Pipeline de Build:** É estritamente proibido o uso de bundlers (Webpack, Vite, Rollup), transpilers (Babel, TypeScript) ou pré-processadores CSS (Sass, Less).
3. **Sem Dependências Externas:** O uso de bibliotecas de terceiros (React, Vue, jQuery) ou frameworks de estilização (Bootstrap, Tailwind) via CDN ou empacotamento local é vetado. Todo CSS e JS deve ser *inline* ou *embedded* no arquivo HTML.
4. **Sem Mutação de Estado Externo:** A página não deve alterar, gerar ou interagir com o script de healthcheck que produz o `engine_health.json`. Seu papel é estritamente de visualização (View-only).

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

Esta especificação foi compilada em conformidade com o `CONSTITUTION.md`, validando os seguintes invariantes:

- **ARTIGO 1, Regra 1 (Strict Stage Isolation):** Este documento atua exclusivamente como especificação normativa. Nenhum código de implementação HTML/JS/CSS é gerado nesta fase.
- **ARTIGO 2, Regra 1 (Baseline Invariance):** A implementação não modificará a estrutura, o formato ou a rotina de geração do arquivo `engine_health.json` existente, preservando os contratos de baseline.
- **ARTIGO 3, Regra 1 (Determinismo e Matriz MoSCoW):** Os critérios de aceitação abaixo são binários e auditáveis, garantindo que a avaliação do PR seja determinística e baseada no atingimento de 100% dos requisitos MUST HAVE.

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz a seguir define os critérios de aceitação para a fase de implementação e validação.

### MUST HAVE (Obrigatório para Merge - 100% de conformidade exigida)
- [ ] **M1. Arquitetura Monolítica:** A entrega deve consistir em um único arquivo chamado `status.html`, contendo toda a marcação, estilização (CSS) e lógica (JS) necessárias.
- [ ] **M2. Zero Dependências:** O arquivo não deve conter nenhuma tag `<link>` ou `<script>` apontando para recursos externos (CDNs ou arquivos locais adicionais, exceto o JSON de dados).
- [ ] **M3. Consumo de Dados:** O script deve ler o arquivo `engine_health.json` e extrair as propriedades correspondentes a: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- [ ] **M4. Renderização Tabular:** Os dados extraídos devem ser renderizados dinamicamente em uma tabela HTML estruturada (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<td>`).
- [ ] **M5. Resiliência de Protocolo (`file://`):** O sistema deve tentar carregar o `engine_health.json` via `fetch()`. Caso a requisição seja bloqueada por políticas de segurança do navegador (CORS em `file://`), a interface deve exibir graciosamente um fallback (ex: um `<input type="file" accept=".json">`) permitindo que o usuário carregue o arquivo manualmente, garantindo o funcionamento direto do sistema de arquivos.

### SHOULD HAVE (Alvo do laço de autoafinação - Maximização esperada)
- [ ] **S1. Indicadores Visuais de Saúde:** A tabela deve aplicar estilização condicional baseada no status do engine (ex: badges ou cores de texto verdes para "Saudável/Online", vermelhas para "Falha/Offline", amarelas para "Degradado").
- [ ] **S2. Formatação de Dados:** A latência deve ser formatada com sufixo "ms" e o horário da coleta deve ser convertido para um formato de data/hora legível para humanos (Locale String).
- [ ] **S3. Design Responsivo e Limpo:** O CSS embutido deve prover uma interface limpa (tipografia sans-serif, espaçamento adequado, bordas sutis na tabela) que se adapte a diferentes tamanhos de tela.
- [ ] **S4. Ordenação de Colunas:** Os cabeçalhos da tabela devem ser clicáveis, permitindo a ordenação ascendente/descendente dos dados (ex: ordenar por Latência ou por Nome).
