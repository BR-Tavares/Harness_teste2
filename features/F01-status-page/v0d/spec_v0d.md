# Especificação Normativa: F01 (v0d)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:36:22Z`
- **Status da Especificação:** Normativa / Ativa (v0d)

---


# Especificação Normativa Executável (spec_v0d.md)
**Requisito:** F01 — Página de Status dos Engines de IA
**Agente Responsável:** Agente 1 (Spec Compiler)
**Versão:** v0.1.0-draft

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

O presente artefato define o contrato de interface e o comportamento de uma página de monitoramento de saúde (Health Status Dashboard) para os engines de IA do REPLICABLE_HARNESS. 

A arquitetura exigida é estritamente **Zero-Dependency** e **Single-File**. O sistema consistirá em um único arquivo HTML (`status.html`) que encapsula sua própria estrutura semântica, estilização (CSS embutido) e lógica de apresentação (Vanilla JavaScript). 

O *Behavioral Blueprint* dita que a página atuará como um consumidor passivo (read-only) do artefato de dados `engine_health.json`. A lógica de hidratação do DOM (DOM hydration) deve ler este arquivo localmente e renderizar uma matriz de dados (tabela) contendo as métricas vitais de cada engine. O design deve prever resiliência contra restrições de segurança de navegadores modernos ao operar sob o protocolo `file://` (CORS/Local File Restrictions), implementando degradação graciosa (graceful degradation) caso a leitura direta seja bloqueada.

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir expansão não autorizada de escopo (*scope creep*) e manter a aderência estrita à arquitetura solicitada, os seguintes itens estão **expressamente excluídos** desta especificação:

1. **Sem Backend ou Servidor de Aplicação:** Nenhuma infraestrutura de servidor (Node.js, Python Flask/FastAPI, etc.) deve ser instanciada para servir a página.
2. **Sem Build Pipeline:** O arquivo não deve requerer transpilação, minificação ou empacotamento (ex: Webpack, Vite, Babel, TypeScript).
3. **Sem Dependências Externas (Zero-Third-Party):** É estritamente proibido o uso de bibliotecas ou frameworks externos (React, Vue, jQuery) ou frameworks de CSS (Tailwind, Bootstrap), mesmo via CDN.
4. **Sem Persistência ou Histórico:** A página exibirá apenas o estado atual (snapshot) contido no arquivo JSON. Não haverá plotagem de gráficos históricos ou armazenamento local (LocalStorage/IndexedDB) de estados anteriores.
5. **Sem Mutação de Dados:** A página não terá capacidade de disparar novos healthchecks ou alterar o arquivo `engine_health.json`. O *contract boundary* é estritamente de leitura.

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

- **ARTIGO 1, Cláusula 1 (Strict Stage Isolation):** Esta especificação não contém código de implementação nem plano de execução. Define unicamente o contrato normativo.
- **ARTIGO 2, Cláusula 1 (Baseline Invariance):** A implementação deste requisito não deve alterar nenhum contrato existente no `Features_state.md` nem modificar arquivos no diretório `governance/`. O artefato gerado é isolado e periférico.
- **ARTIGO 4, Cláusula 2 (Anti-Drift Anchoring):** Os limites de escopo (NON-GOALS) foram explicitamente declarados para garantir que o Agente 2 (Plan Architect) e o Build Runner não introduzam complexidade acidental (ex: adicionar um servidor local para contornar CORS).

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz de corte a seguir será utilizada pelo `scripts/eval_moscow.py` para cômputo determinístico de elegibilidade de merge.

### 🔴 MUST HAVE (Obrigatório para 100% de aprovação base)
- **MH-01:** O artefato entregue deve ser um único arquivo nomeado `status.html`.
- **MH-02:** O arquivo deve conter HTML5 semântico, CSS embutido (`<style>`) e JavaScript embutido (`<script>`), sem nenhuma requisição de assets externos.
- **MH-03:** O script deve realizar a leitura do arquivo `engine_health.json` localizado no mesmo diretório (via `fetch('./engine_health.json')` ou API nativa equivalente).
- **MH-04:** O DOM deve renderizar dinamicamente uma tabela contendo exatamente 4 colunas: **Nome do Engine**, **Status**, **Latência (ms)** e **Horário da Coleta**.
- **MH-05:** O sistema deve funcionar ao ser aberto diretamente do sistema de arquivos (protocolo `file://`).
- **MH-06:** O script deve implementar tratamento de erros explícito (Try/Catch). Se o navegador bloquear a leitura do JSON via protocolo `file://` devido a políticas de CORS, a interface deve exibir uma mensagem de erro amigável orientando o usuário sobre a restrição de segurança do navegador, em vez de falhar silenciosamente.

### 🟡 SHOULD HAVE (Alvo do laço de autoafinação de 3 retries)
- **SH-01:** A tabela deve apresentar indicadores visuais de saúde (ex: badges ou cores de texto) baseados no valor do Status (ex: Verde para "Healthy"/"Online", Vermelho para "Unhealthy"/"Offline").
- **SH-02:** O "Horário da Coleta" (timestamp) proveniente do JSON deve ser formatado via JavaScript para uma string de data/hora legível por humanos no fuso horário local do usuário (ex: `Intl.DateTimeFormat`).
- **SH-03:** O design (CSS) deve ser responsivo, garantindo que a tabela não quebre o layout em resoluções menores (ex: uso de `overflow-x: auto` no container da tabela).
- **SH-04:** A interface deve incluir um botão de "Atualizar Dados" (Refresh) que re-execute a função de leitura do JSON e re-hidrate a tabela sem necessidade de recarregar a página inteira (F5).
