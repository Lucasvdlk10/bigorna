# Pesquisa de harnesses — onde acertam, onde erram, e o que o Bigorna aprende

Data: 22/12/2026. Fontes citadas ao final. Onde não confirmei, digo explicitamente.

## Confirmação de open source hoje

- **Hermes Agent** (Nous Research): MIT, Python. Confirmado.
- **OpenClaw** (OpenClaw Foundation): MIT, TypeScript/Node. Confirmado, continua open source.
- **Goose** (AAIF/Linux Foundation, nasceu na Block): Apache-2.0, núcleo Rust. Confirmado.
- **OpenCode**: MIT. **Aider**: Apache-2.0. **Cline**: Apache-2.0. **OpenHands**: MIT. **SWE-agent/mini-SWE-agent**: MIT. **Codex CLI** (OpenAI): Apache-2.0, Rust. **Gemini CLI**: Apache-2.0.
- **Continue**: Apache-2.0, mas repositório read-only após aquisição pela Cursor em 2026 — código aberto, projeto congelado. Não confirmado por fonte primária nesta pesquisa; tratar como risco.

## Tabela comparativa

| Harness | Linguagem | Acerto principal | Erro principal | Por quê |
|---|---|---|---|---|
| OpenClaw | TypeScript | Gateway universal: 20+ canais de chat, sempre ligado | Superfície de ataque enorme; skills maliciosas no ClawHub (incidente ClawHavoc, 341 skills), CVEs de RCE | Quanto mais canal e extensão, mais porta de entrada; confiança em skill de terceiro sem auditoria |
| Hermes | Python | Loop de aprendizado: memória curada pequena, escreve as próprias skills, backends de execução isolados (Docker/SSH) | CVEs em 2026 (injeção em Skills Guard, falha em shell.exec); Python pesa em startup/pacote | Auto-melhoria sem trava vira superfície; linguagem interpretada cobra em distribuição |
| Goose | Rust | MCP-first: toda ferramenta é servidor MCP, 70+ extensões, binário único, segurança em camadas com inspetor | Startup mais lento e extensão travada bloqueia o loop; complexidade de workspace grande | Subprocesso por ferramenta isola, mas adiciona latência e ponto de falha |
| Codex CLI | Rust | Sandbox por sistema operacional (Seatbelt/Landlock/bubblewrap), motor de turno maduro p/ execuções longas | Workspace gigante (70+ crates), difícil de estudar/forkar | Segurança de verdade exige código por plataforma; escala cobra simplicidade |
| OpenCode | TypeScript | Agnóstico de provedor, comunidade grande, sessões paralelas | Sem frota de VMs; revisão de código manual | Foco em cliente local, não em plataforma |
| Aider | Python | Git nativo: commit por mudança, repo map barato (PageRank sobre tree-sitter, 1–4k tokens) | Um checkout por sessão, sem autonomia longa | Unidade de trabalho é o commit; contexto global barato vence busca cara |
| Cline | TypeScript | Aprovação passo a passo com diff, governança | Lento para tarefa longa sem supervisão | Controle humano em tudo troca velocidade por confiança |
| OpenHands | Python/TS | Tarefas longas delegadas, sandbox Docker, plano de controle self-hosted | Pesado de operar; loop roda em servidor separado | Plataforma, não ferramenta: ganha escala, perde leveza |
| SWE-agent | Python | Interface agente-computador desenhada p/ benchmark, reprodutível | Feito p/ pesquisa, não p/ uso diário | Otimiza métrica, não experiência |
| Continue | TypeScript | Recuperação de contexto real (FTS5 + embeddings) | Projeto congelado (read-only) | Dependência de empresa única; aquisição mata o roadmap |

## Harnesses em Rust especificamente

- **Goose**: referência de produto Rust — loop, provedores, sessões SQLite, segurança em camadas. Erro a evitar: tudo via subprocesso MCP desde o dia um.
- **Codex CLI**: referência de sandbox e motor de turno. Erro a evitar: 70+ crates antes de ter usuário.
- **Rig (rig-core)**: biblioteca, não produto; 20+ provedores, mas churn alto (62 versões, aviso de breaking change) — se usar, fixar versão.
- **ADK-Rust, Anda, agent-harness**: frameworks jovens; úteis como leitura, arriscados como base. Não confirmei maturidade de produção de nenhum deles.
- Padrão: Rust ganha em binário único, startup e sandbox; perde em velocidade de desenvolvimento e ecossistema de IA menor que Python/TS.

## Padrões de acerto

1. **Contexto barato e curado vence contexto gigante**: repo map do Aider, memória pequena do Hermes, resumo rolante.
2. **Aprovação explícita para escrita/execução** (Cline, Goose SmartApprove) gera confiança sem travar leitura.
3. **Sandbox de verdade** (Codex, OpenHands Docker) é o que permite autonomia longa.
4. **Agnóstico de provedor com fallback** é requisito, não diferencial.
5. **Git como unidade de trabalho e auditoria** (Aider) facilita desfazer e revisar.

## Padrões de erro

1. **Extensão/skill de terceiro sem auditoria** vira malware (ClawHub) ou injeção (Hermes).
2. **Superfície grande cedo demais**: canais, frontend, áudio e maestro antes do loop sólido.
3. **Memória que só cresce** estoura contexto e custo; sem compactação, o agente fica burro e caro.
4. **Depender de um provedor/empresa** congela o projeto (Continue) ou prende o usuário.
5. **Complexidade de workspace** antes de validar uso real (Codex como anti-exemplo de escala, não de qualidade).

## Recomendações concretas para o Bigorna

1. **Começar pelo loop CLI local** com 4 ferramentas (ler, listar, escrever com aprovação, rodar comando com aprovação), SQLite WAL desde o início — é o acerto comum de Goose/Hermes sem o peso deles.
2. **Ferramentas nativas primeiro, MCP depois**: evitar o erro do Goose de subprocesso para tudo; MCP entra como extensão opcional na v2.
3. **Memória curada e pequena**: fatos fixados + resumo rolante + últimas mensagens, com orçamento de tokens explícito — padrão Hermes/Aider.
4. **Sandbox por workspace** com trava de caminho desde a v1; sandbox de SO (Landlock na VPS Linux) na etapa de produção.
5. **FreeLLMAPI só local na VPS**, harness como única porta com login; registrar modelo que respondeu e motivo do roteamento.
6. **Um bloco por commit, revisão antes do próximo**; nada de frontend/áudio/maestro antes do loop provado — erro nº 2 acima.
7. **Se usar Rig, fixar versão**; preferir dependências mínimas e estáveis (tokio, reqwest, rusqlite, serde).
8. **Skills só próprias no início**; skill de terceiro só com auditoria e assinatura, aprendendo com ClawHavoc.

## Fontes

- Hermes vs OpenClaw (licenças, arquitetura, CVEs): https://openagents.org/agents/compare/hermes-vs-openclaw ; https://explainx.ai/blog/hermes-agent-vs-openclaw-comparison-2026 ; https://dev.to/voracompute/hermes-agent-vs-openclaw-vs-pi-coding-agent-architecture-full-install-and-eu-api-setup-1b2m
- Goose (Rust, MCP-first, AAIF): https://dev.to/kaitoii11/getting-to-know-goose-the-open-source-ai-agent-behind-the-agentic-ai-foundation-ho3 ; https://codex.danielvaughan.com/2026/04/07/goose-mcp-native-architecture/
- Comparativo Cline/Aider/Continue/OpenHands: https://aicraftguide.com/article/cline-vs-aider-vs-continue-vs-openhands-2026
- Licenças e status 2026: https://www.critique.sh/comparisons/best-open-source-coding-agents-2026 ; https://capy.ai/resources/best-open-source-ai-coding-agents
- Loop e contexto por projeto: https://llms-technical-reviews.com/compare/coding-agents/
- Ecossistema Rust (Rig, Goose, ADK-Rust): https://www.arewelearningyet.com/agents/ ; https://wuu73.org/aiguide-legacy/infoblogs/coding_agents/index.html

## Insights e pontos de melhoria para o Bigorna (evolução 22/12/2026)

### O que os harnesses em Node.js/TypeScript acertaram — copiar a ideia, não a linguagem
- **OpenClaw**: gateway sempre ligado e canais de chat provam demanda por agente 24/7 acessível do celular. Copiar: daemon leve na VPS + interface web simples. Evitar: 20+ canais e skills de terceiro sem auditoria (ClawHavoc) — superfície de ataque.
- **OpenCode**: agnóstico de provedor e sessões paralelas viraram padrão esperado. Copiar: adapter OpenAI-compatible único (FreeLLMAPI) + sessões isoladas por projeto em SQLite. Evitar: depender de runtime Node pesado e ecossistema npm para distribuição; em Rust, binário único resolve.
- **Cline**: aprovação passo a passo com diff gera confiança. Copiar: aprovação explícita para escrita/comando, leitura livre. Evitar: aprovar tudo, que mata autonomia longa.
- **Pi**: prompt de sistema abaixo de 1.000 tokens e loop mínimo auditável cresceram rápido. Copiar: contexto inicial enxuto, skills sob demanda. Evitar: poucos trilhos de segurança por design.
- **Continue**: recuperação de contexto com FTS5 + embeddings é o acerto técnico; o erro foi governança de empresa única. Copiar: busca FTS5 no SQLite. Evitar: dependência de um provedor/empresa.

### O que erraram em Node/TS — evitar em Rust
- Distribuição frágil (Node, npm, dependências) e startup/memória maiores: Rust entrega binário único e baixo consumo, ideal para VPS free.
- Extensão/plugin executando código arbitrário sem sandbox: no Bigorna, ferramenta nativa primeiro, extensão só com auditoria.
- Superfície grande cedo demais (canais, frontend, áudio): loop CLI provado antes.

### Pontos de melhoria concretos, por etapa
1. Loop CLI com 4 ferramentas e trava de caminho no workspace.
2. SQLite WAL: projetos, sessões, mensagens canônicas, fatos fixados, resumo rolante, FTS5.
3. Orçamento de tokens por sessão e compactação de saída de ferramenta com registro de economia.
4. Roteamento por tarefa com fallback e registro do modelo que respondeu.
5. Daemon na VPS com login, FreeLLMAPI só local, frontend Cloudflare depois.
6. Sandbox de SO (Landlock) na etapa de produção; skills só próprias até haver auditoria.

## Harnesses open source novos em desenvolvimento (2025–2026)

| Projeto | Etapa | O que promete | Fonte |
|---|---|---|---|
| DeepSeek Harness (dsh) | Developer preview desde 13/08/2026, MIT | Tudo é plugin, inclusive o loop; web UI + headless; breaking changes assumidas | pinggy.io, guancyxx.cn |
| Pi | 1.0 em 01/10/2026, MIT | Loop mínimo auditável, prompt <1k tokens, extensões TS | tesrac.dev |
| Omnigent (Databricks) | Alpha open source Apache-2.0 desde 13/06/2026; managed em beta | Meta-harness: compor harnesses/modelos por YAML, políticas de controle, sessão compartilhável | adesso.de |
| Grok Build (xAI) | Open source Apache-2.0 em 07/2026, Rust TUI | Harness oficial xAI, plan mode, subagentes em worktree | guancyxx.cn |
| jcode | Ativo, MIT, Rust, criado 01/2026 | Multi-agente paralelo com processo compartilhado, ~3,3 MB por sessão, self-dev mode | github.com/1jehuang/jcode |
| loop (Soket AI) | Developer preview alpha, Apache-2.0, Rust | Loop + sessões + sandbox + API unificada de provedores, leve para agentes longos | github.com/soketlabs/loop |
| Emptyhand | 0.2.1, MIT, Rust, público 13/12/2026 | Uma ferramenta bash, prompt curto, transcript editável pelo modelo, binário único; sem sandbox | remadewithrust.com |
| Sakana Code | Experimental, Apache-2.0, Rust, 15/12/2026 | Tudo substituível via plugin/WASM; modelo padrão pago e fechado | asai.nz |
| ADK-Rust | v3.1.0, Apache-2.0, 51 crates | Framework completo: agentes autônomos, voz realtime, memória, ferramentas | github.com/zavora-ai/adk-rust |
| Strands harness-rs | Developer preview, Apache-2.0, Rust | Harness montado via create_harness(), limites de turno/tokens, MCP, guardrails | github.com/strands-agents/harness-sdk |
| CodeWhale / Reasonix | Ativos, MIT | Rust TUI multi-provedor / agente DeepSeek para execuções longas sem supervisão | pinggy.io |
| OpenHands 1.0 | 1.0 em 07/11/2026, MIT | APIs estáveis, sandbox Docker, operações com rollback | agentmarketcap.ai |

Leitura para o Bigorna: a tendência de 2026 é loop pequeno e auditável (Pi, Emptyhand), composição por plugin (dsh, Omnigent, Sakana) e Rust para performance (jcode, loop, Grok Build). O Bigorna acerta se juntar loop enxuto + memória curada + sandbox, sem copiar a complexidade de plugin antes de validar uso.
