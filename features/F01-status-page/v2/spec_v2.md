# Especificação Normativa: F01 (v2)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T14:59:22Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v2)

---


# spec_v2.md

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

O presente documento estabelece a especificação normativa para o **Requisito F01 — Página de Status**. O artefato a ser construído é um *dashboard* de telemetria estático, materializado em um único arquivo HTML (`status.html`). 

O **Contract Boundary** deste artefato define que ele deve atuar como um consumidor passivo de dados locais. Ele deve ler o estado consolidado no arquivo `engine_health.json` (gerado previamente por um processo de *healthcheck* externo) e projetar essas informações no DOM (Document Object Model) em formato tabular. A restrição arquitetural primária exige que a execução ocorra de forma autônoma e nativa diretamente do sistema de arquivos (protocolo `file://`), garantindo portabilidade absoluta e resiliência contra falhas de infraestrutura de rede.

A interface deve expor as seguintes métricas fundamentais de cada *engine* de IA:
- Nome do Engine (Identificador)
- Status (Estado de saúde atual)
- Latência (Tempo de resposta em milissegundos)
- Horário da Coleta (Timestamp da última verificação)

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir a expansão não autorizada de escopo (*scope creep*) e manter a aderência estrita à arquitetura *zero-dependency*, os seguintes itens estão expressamente fora do escopo:

1. **Sem Backend ou Servidores Locais:** O artefato não deve requerer Node.js, Python HTTP Server, Nginx ou qualquer outro servidor web para ser visualizado.
2. **Sem Build Pipeline:** É terminantemente proibido o uso de bundlers (Webpack, Vite, Rollup) ou transpiladores (Babel, TypeScript). O código deve ser *Vanilla* (HTML/CSS/JS puro).
3. **Sem Dependências Externas:** O uso de bibliotecas de terceiros via CDN (como React, Vue, TailwindCSS, Bootstrap ou jQuery) é vetado. Todo o CSS e JS necessário deve ser *inline* ou encapsulado no próprio arquivo HTML.
4. **Sem Persistência ou Histórico:** A página não deve calcular médias, armazenar histórico no `localStorage` ou plotar gráficos de evolução temporal. O escopo é restrito a exibir o estado atual (*snapshot*) contido no JSON.

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

A construção desta especificação e sua subsequente implementação estão ancoradas nas seguintes regras constitucionais do `REPLICABLE_HARNESS v6`:

- **ARTIGO 1 — Separação Estrita de Fases e Papéis:** Este documento atua exclusivamente como especificação normativa. Nenhuma linha de código de implementação ou plano de tarefas é gerada aqui. O *Build Runner* deverá se restringir a criar o arquivo `status.html` sem alterar a lógica do *healthcheck* existente.
- **ARTIGO 2 — Inviolabilidade da Linha de Base:** A adição desta página de status não deve alterar, mover ou modificar o arquivo `engine_health.json` ou qualquer contrato definido em `governance/Features_state.md`. O acesso ao JSON é estritamente de leitura (*read-only*).
- **ARTIGO 4 — Prevenção de Deriva Cognitiva:** Os limites de escopo (NON-GOALS) definidos na Seção 2 atuam como âncora para garantir que o *Plan Architect* (Agente 2) não inclua tarefas de configuração de infraestrutura não solicitadas.

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz de corte a seguir será utilizada pelo `scripts/eval_moscow.py` para cômputo determinístico do score de validação.

### MUST HAVE (Obrigatório - 100% exigido para merge)
- [ ] **MH-01:** O artefato entregue deve ser um único arquivo nomeado `status.html`.
- [ ] **MH-02:** O arquivo deve ser construído exclusivamente com HTML, CSS e JavaScript nativos (*Vanilla*), sem nenhuma chamada a CDNs ou arquivos externos (exceto o JSON de dados).
- [ ] **MH-03:** O script interno deve ler os dados do arquivo local `engine_health.json` localizado no mesmo diretório (ou caminho relativo especificado).
- [ ] **MH-04:** A interface deve renderizar uma tabela contendo exatamente quatro colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- [ ] **MH-05:** A página deve renderizar os dados com sucesso quando aberta diretamente no navegador via protocolo `file://` (O *Plan Architect* e o *Build Runner* devem prever e contornar restrições de CORS de arquivos locais nativas dos navegadores, garantindo a funcionalidade exigida).

### SHOULD HAVE (Altamente Recomendado - Alvo do laço de autoafinação)
- [ ] **SH-01:** Implementar *feedback* visual semântico na tabela baseado no status (ex: texto ou ícone verde para *healthy*/online, vermelho para *unhealthy*/offline).
- [ ] **SH-02:** Implementar tratamento de erros amigável (*graceful degradation*) na interface caso o arquivo `engine_health.json` não seja encontrado, esteja malformado ou o navegador bloqueie a leitura via `file://`.
- [ ] **SH-03:** O CSS encapsulado deve prover um layout responsivo básico, garantindo que a tabela seja legível em diferentes tamanhos de janela.
- [ ] **SH-04:** Formatação adequada da coluna "Horário da Coleta" para um formato de data/hora legível por humanos (ex: `DD/MM/YYYY HH:MM:SS`), caso o JSON forneça um *timestamp* bruto.
