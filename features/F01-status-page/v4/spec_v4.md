# Especificação Normativa: F01 (v4)

---

## 📑 Metadados de Auditoria (Compiler Provenance)
- **Identidade do Compilador:** `Google Gemini 3.1 Pro (gemini-3.1-pro-preview)`
- **Versão Técnica do Modelo:** `gemini-3.1-pro-preview`
- **Data e Horário da Compilação:** `2026-08-14T16:02:49Z`
- **Hash SHA-256 do Requisito de Entrada:** `a54240db8c6f9adcbd588af140e87f50d9a51fcce126ffc6138a7a531912f394`
- **Referência do Motor (Harness Ref):** `v6.1`
- **Status do Artefato:** Normativo / Ativo (v4)

---


```markdown
# spec_v4.md — Especificação Normativa: F01 - Página de Status dos Engines de IA

**Documento de Referência:** Requisito F01
**Agente Responsável:** Agente 1 (Spec Compiler)
**Status:** COMPILADO / PRONTO PARA PLANEJAMENTO

## 🎯 1. Visão Geral e Desenho Comportamental (Behavioral Blueprint)

A presente especificação define o contrato arquitetural para a **Página de Status dos Engines de IA** (Requisito F01). O artefato final consistirá em uma aplicação *Single-Page* de arquivo único (SPA *Zero-Dependency*), operando estritamente sob o protocolo `file://`. 

O *Behavioral Blueprint* dita que a interface atuará como um consumidor passivo (Read-Only) do estado materializado no arquivo local `engine_health.json`. A hidratação do estado (State Hydration) ocorrerá em tempo de execução no lado do cliente (Client-Side Rendering via Vanilla JavaScript), mapeando o payload JSON para uma estrutura tabular no DOM.

**Contract Boundaries (Limites de Contrato):**
- **Input:** Arquivo `engine_health.json` localizado no mesmo diretório ou em caminho relativo acessível.
- **Output:** Renderização visual no DOM (Tabela de Status).
- **Environment:** Navegadores web modernos operando sem servidor web local (acesso direto ao sistema de arquivos).

**Estrutura de Dados Esperada (Data Schema Contract):**
O artefato deve ser capaz de realizar o *parsing* de um array de objetos contendo, no mínimo, as seguintes chaves semânticas:
- `engine_name` (String)
- `status` (String/Enum)
- `latency_ms` (Number)
- `timestamp` (String/ISO 8601)

## 🚫 2. Limites de Escopo (NON-GOALS)

Para prevenir a expansão não autorizada de escopo (*Scope Creep*) e garantir a aderência à arquitetura *Zero-Dependency*, os seguintes itens estão **expressamente excluídos** desta implementação:

1. **Sem Infraestrutura de Backend:** Não haverá instâncias de servidores (Node.js, Python HTTP server, etc.) para servir a página ou a API.
2. **Sem Pipeline de Build:** O uso de bundlers (Webpack, Vite, Rollup), transpiladores (Babel, TypeScript) ou pré-processadores CSS (SASS/LESS) é estritamente proibido.
3. **Sem Dependências Externas (Third-Party Libraries):** Proibido o uso de frameworks JS (React, Vue, Angular) ou bibliotecas CSS (Bootstrap, Tailwind via CDN). Todo o código deve ser *Vanilla* e contido no próprio arquivo HTML.
4. **Sem Persistência Histórica:** A página não calculará médias de latência históricas nem armazenará estados anteriores; ela refletirá exclusivamente o *snapshot* atual contido no JSON.
5. **Sem Mutação de Estado:** A interface não terá botões para reiniciar engines ou alterar configurações. É uma *view* estritamente de leitura.

---

## 🏛️ 3. Invariantes Constitucionais Afetados (INVARIANTS TOUCHED)

Esta especificação foi compilada sob estrita observância do **CONSTITUTION.md**:

- **ARTIGO 1, Cláusula 1 (Strict Stage Isolation):** Este documento atua exclusivamente como especificação normativa (`spec_v4.md`). Nenhum código-fonte, script de implementação ou plano de execução (`plan_vN.md`) está contido aqui.
- **ARTIGO 2, Cláusula 1 e 2 (Baseline Invariance):** A adição desta página de status não altera, sobrescreve ou quebra contratos preexistentes no `Features_state.md`. Trata-se de um artefato isolado de observabilidade que não interfere na lógica de governança ou nos *core engines* do *harness*.
- **ARTIGO 4, Cláusula 2 (Anti-Drift Anchoring):** Os limites de escopo (NON-GOALS) foram explicitamente declarados para ancorar o Agente 2 (Plan Architect) e o Build Runner, impedindo a introdução de complexidade acidental.

---

## 📊 4. CRITÉRIOS DE ACEITAÇÃO MoSCoW

A matriz de corte a seguir será utilizada pelo `scripts/eval_moscow.py` para cômputo determinístico de elegibilidade de *merge*.

### 🔴 MUST HAVE (Obrigatório para 100% de aprovação base)
- **MH-01:** A aplicação inteira (HTML, CSS, JS) deve estar encapsulada em um único arquivo (ex: `status.html`).
- **MH-02:** A aplicação deve ler os dados do arquivo `engine_health.json` utilizando APIs nativas do navegador (ex: Fetch API).
- **MH-03:** A interface deve renderizar uma tabela contendo exatamente 4 colunas: Nome do Engine, Status, Latência (ms) e Horário da Coleta.
- **MH-04:** O arquivo deve ser executável diretamente do sistema de arquivos (protocolo `file://`).
- **MH-05:** **Tratamento de Exceção de CORS/Security:** Caso a política de segurança do navegador bloqueie a leitura de arquivos locais via `fetch` no protocolo `file://`, a aplicação deve capturar a exceção e exibir uma mensagem de erro amigável e diagnóstica na interface, explicando a limitação do navegador, em vez de falhar silenciosamente.

### 🟡 SHOULD HAVE (Alvo do laço de autoafinação de 3 retries)
- **SH-01:** Indicadores visuais de saúde (Color-coding): O status deve refletir cores semânticas (ex: Verde para "Healthy"/"Online", Vermelho para "Error"/"Offline", Amarelo para "Degraded").
- **SH-02:** Design responsivo básico utilizando CSS Grid ou Flexbox nativo, garantindo legibilidade em diferentes resoluções de tela sem quebra de layout.
- **SH-03:** Formatação amigável do `timestamp` (Horário da Coleta) para o *locale* do usuário, convertendo strings ISO 8601 para um formato de data/hora legível.
- **SH-04:** Mecanismo de *Auto-Refresh* (Polling) configurável via interface (ex: um checkbox para "Atualizar a cada 5 segundos"), condicionado ao sucesso da leitura inicial do arquivo.
```
