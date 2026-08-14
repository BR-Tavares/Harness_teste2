# Especificação Normativa: F01 (v5)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:08:23Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1.0`
- **Status do Artefato:** Normativo / Ativo (v5)

---


# Especificação Normativa Executiva (`spec_v5.md`)
**Requisito:** F01 — Página de Status dos Engines de IA
**Agente:** Agente 1 (Spec Compiler)
**Versão do Harness:** REPLICABLE_HARNESS v6

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

O presente artefato define a especificação normativa para a construção de um *Dashboard* de telemetria estático (Página de Status). O objetivo arquitetural é fornecer uma interface de observabilidade de leitura única (*read-only observability interface*) para o estado de saúde dos motores de IA do *harness*.

**Contract Boundary & State Hydration:**
A aplicação operará sob um paradigma de *Zero-Dependency* e *Zero-Build*. A hidratação do estado da interface (DOM) será feita exclusivamente através da ingestão assíncrona ou leitura direta do artefato de dados local `engine_health.json`. A renderização deve transmutar este payload JSON em uma estrutura tabular semântica, operando nativamente no contexto do protocolo `file://` do navegador, sem a intermediação de servidores web (HTTP/S).

**Data Schema Expectation (Contrato de Entrada):**
O artefato deve prever a leitura de uma estrutura de dados contendo, no mínimo, as seguintes entidades por engine:
- Identificador/Nome do Engine
- Estado atual (*Status*)
- Latência aferida (em milissegundos)
- *Timestamp* da última coleta

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir a expansão não autorizada de escopo (*scope creep*) e garantir a aderência estrita ao Artigo 4 da Constituição, os seguintes itens estão **expressamente excluídos** desta implementação:

1. **Sem Backend ou Servidores de Aplicação:** Nenhuma infraestrutura de servidor (Node.js, Python Flask/FastAPI, Nginx) deve ser instanciada ou requerida para servir a página.
2. **Sem Pipelines de Build:** É proibida a utilização de *bundlers* ou transpiladores (Webpack, Vite, Babel, TypeScript). O código deve ser interpretável nativamente pelos motores V8/SpiderMonkey padrão.
3. **Sem Dependências Externas (CDN/Bibliotecas):** O uso de frameworks CSS (Tailwind, Bootstrap) ou bibliotecas JS (React, Vue, jQuery) via CDN ou módulos locais é estritamente vetado. Todo o CSS e JS deve ser *Vanilla* e encapsulado no próprio arquivo HTML.
4. **Sem Mutação de Estado (Write Operations):** A interface não deve possuir botões ou gatilhos para forçar novos *healthchecks* ou alterar o arquivo JSON.
5. **Sem Persistência Histórica:** A página renderizará apenas o estado pontual (*snapshot*) contido no arquivo JSON no momento da carga, sem gráficos de série temporal ou armazenamento em *LocalStorage*.

---

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

- **ARTIGO 1 — Separação Estrita de Fases e Papéis:** Esta especificação não contém código de implementação ou plano de tarefas. O *Plan Architect* (Agente 2) deverá derivar a estratégia técnica para contornar as restrições de CORS do protocolo `file://` ao ler o JSON, sem violar a regra de arquivo único.
- **ARTIGO 2 — Inviolabilidade da Linha de Base:** A criação deste artefato HTML é estritamente aditiva. Não altera, substitui ou deprecia nenhum contrato estabelecido no `Features_state.md` ou na pasta `governance/`.
- **ARTIGO 4 — Prevenção de Deriva Cognitiva:** O escopo está ancorado exclusivamente na renderização tabular dos 4 pontos de dados solicitados.

---

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz de corte abaixo será utilizada pelo `scripts/eval_moscow.py` para cômputo determinístico de elegibilidade de *merge*.

### 🔴 MUST HAVE (Obrigatório para 100% de aprovação base)
- [ ] **MH-01:** O artefato final deve ser um único arquivo HTML (`status.html`), contendo toda a marcação, estilização (`<style>`) e lógica de hidratação (`<script>`).
- [ ] **MH-02:** O arquivo deve abrir e renderizar os dados corretamente quando executado diretamente do sistema de arquivos (via protocolo `file://`), sem depender de um `localhost`.
- [ ] **MH-03:** A lógica de cliente deve ler/processar o arquivo local `engine_health.json`.
- [ ] **MH-04:** A interface deve apresentar uma tabela HTML (`<table>`) contendo exatamente 4 colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- [ ] **MH-05:** O artefato não deve realizar nenhuma requisição de rede para recursos externos (fontes, estilos, scripts).

### 🟡 SHOULD HAVE (Alvo do laço de autoafinação de 3 retries)
- [ ] **SH-01:** Implementar tratamento de exceção elegante (*Graceful Degradation*). Se o arquivo `engine_health.json` não for encontrado ou a leitura for bloqueada pelas políticas de segurança do navegador no protocolo `file://`, a interface deve exibir uma mensagem de erro clara e amigável ao usuário, orientando sobre o problema.
- [ ] **SH-02:** Aplicar *Feedback Visual Semântico* na tabela (ex: indicativos visuais em verde para status saudável/online e vermelho para falhas/offline).
- [ ] **SH-03:** O design da tabela e da página deve ser responsivo e possuir uma tipografia limpa utilizando fontes seguras do sistema (*System Fonts*), garantindo legibilidade sem CSS externo.
