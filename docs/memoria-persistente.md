# Memória persistente boa e barata — quem resolveu, e o que o Bigorna copia

Pesquisa de 22/12/2026. Números de benchmark são dos próprios projetos/fornecedores salvo indicação contrária; tratar como alegação, não medição independente.

## Resumo executivo

Ninguém "resolveu" memória de agente de forma definitiva, mas o padrão vencedor está claro e é barato:

1. **Não replayar histórico**: extrair fatos atômicos e recuperar só os relevantes (mem0 alega ~90% menos tokens que contexto cheio; média <7 mil tokens/recuperação vs 25 mil+).
2. **Um arquivo SQLite** com FTS5 (BM25) + vetor opcional (sqlite-vec) + grafo leve de entidades resolve a escala de um usuário/projeto sem servidor de banco.
3. **Fato com validade temporal e proveniência**: fato novo invalida o antigo sem apagar (Graphiti/Zep, Holographic, Hindsight).
4. **Consolidação em background** ("dreaming"/reflect) fora do caminho quente, com orçamento de tokens explícito.
5. **Escrita determinística antes de LLM**: regras store/merge/supersede/skip evitam pagar LLM a cada escrita (Pamet, Holographic sem extração automática).

Para o Bigorna (Rust + SQLite WAL, VPS Oracle + FreeLLMAPI): copiar o desenho do Holographic/Pamet (SQLite, FTS5, trust score, histórico versionado, zero chamada de modelo por padrão) + extração de fatos estilo mem0 usando modelo gratuito do FreeLLMAPI em background + validade temporal estilo Graphiti nas tabelas que já existem no PRD (`memory_facts`, `messages`, `tool_runs`).

## Tabela comparativa

| Projeto | Linguagem | Licença | Como funciona | Custo de tokens | Copiar pro Bigorna |
|---|---|---|---|---|---|
| mem0 | Python/TS | Apache-2.0 | Extrai fatos via LLM (add), decide ADD/UPDATE/DELETE/NOOP, busca multi-sinal (vetor+keyword+entidade+data) | Alegação: ~90% economia, <7k tokens/recuperação; escrita custa 1 chamada LLM | Pipeline extrair→reconciliar→recuperar top-k; operações explícitas |
| Letta/MemGPT | Python→TS (Letta Code) | Apache-2.0 | Blocos de memória tipados com limite por bloco; hoje MemFS: arquivos Markdown versionados em git, dreaming em background | Blocos fixos no prompt (custo previsível); sem benchmark de tokens comparável encontrado | Limite rígido por bloco; memória legível/editável; dreaming |
| Graphiti (Zep) | Python | Apache-2.0 | Grafo temporal: entidades/fatos com janela de validade, proveniência até o episódio, busca híbrida semântica+BM25+grafo | Extração LLM por episódio (~US$0,007/chat em teste de terceiro); exige Neo4j/FalkorDB | Validade temporal + invalidação sem apagar; proveniência |
| Hindsight (Vectorize) | Python (SDK Rust) | MIT | retain/recall/reflect; 4 redes (fatos do mundo, experiências, observações, modelos mentais); Postgres+pgvector | Cloud: US$10/M tokens retidos, US$0,75/M recuperados; recall com orçamento (padrão 4096) | Orçamento de tokens no recall; consolidação em observações; reflect citado |
| Cognee | Python | Apache-2.0 | Grafo+vetor+relacional (Ladybug/LanceDB/SQLite padrão); remember/recall/improve/forget; modo local sem chave (GLiNER) | Ingestão cara: nota própria de 23–25× o corpus em tokens; retorno ~5× mais texto que mem0 em teste de terceiro | Ontologia customizável; modo sem chave; evitar ingestão pesada |
| Basic Memory | Python | AGPL-3.0 | Arquivos Markdown são a verdade; SQLite é índice derivado reconstruível; grafo por wikilinks; MCP | Zero chamada LLM própria; custo é o que o agente lê | Arquivo legível como verdade, índice descartável (atenção: AGPL, não embutir código) |
| Holographic (Hermes) | Python | MIT (Hermes) | SQLite local, FTS5 + entidades/aliases + HRR (vetores sem modelo), trust score, histórico versionado, injeta até ~5 fatos/turno | Zero por padrão: sem API, sem rede, sem modelo; "ok, obrigado" = 0 tokens | **Desenho-base recomendado**: trust score, versionamento, injeção limitada |
| sqlite-vec | C | MIT/Apache-2.0 | Extensão vetorial dentro do SQLite, sem dependências, pre-v1 | Zero tokens; custo é gerar embedding | Vetor no mesmo arquivo quando FTS5 falhar em paráfrase |
| Pamet | Rust | não confirmado na fonte lida | Event-sourced: log append-only, SQLite+sqlite-vec+FTS5 como visão reconstruível, embedder ONNX local, regras determinísticas de escrita | Zero rede/LLM na escrita; 54,4 ms p50 a 26,8 mil memórias (alegação) | Log de eventos reconstruível; regra antes de LLM; RRF |
| HaroMemory | Rust | Apache-2.0 | Sem vetor/sem embedding: texto estruturado em 3 camadas num SQLite, prefix-KV-cache append-only, MCP | Zero embedding; alega 86,7% LongMemEval-S, 65,8% LoCoMo (auto-reportado, projeto novo/pequeno) | Prefixo estável p/ cache de KV; desconfiar de benchmark sem reprodução |
| mcp-memory | Rust | Apache-2.0 | Binário único, SQLite WAL, grafo de conhecimento + busca semântica/híbrida, MCP stdio/HTTP | Sem serviço externo; custo de embedding não detalhado na fonte | Um binário + um arquivo como meta de empacotamento |
| local-memory | Rust | MIT | SQLite+sqlite-vec+FTS5 trigram, embeddings via llama.cpp local, MCP | Zero rede após baixar modelo; 4–10 MB RSS ocioso (alegação) | Embedding local opcional e desligável |
| associative-memory | Python | não confirmado na fonte lida | SQLite WAL + daemon RAM, FTS5 BM25 + cosseno + PageRank 2-hop, injeção automática por hook, decaimento Ebbinghaus | Recall offline ~5–6 ms (alegação); modo zero-chave existe | Hook de injeção automática; decaimento; PageRank leve |

## Detalhes por projeto

### mem0 — o padrão "extrair fato, não guardar conversa"
Duas chamadas: `add()` depois do chat, `search()` antes de responder. Extração via LLM vira fatos curtos; atualização compara com memórias similares e decide ADD/UPDATE/DELETE/NOOP; fato contradito é marcado como substituído e ligado ao novo. Busca multi-sinal. Fraqueza: toda escrita paga LLM; é camada de memória de usuário, não sistema de arquivos/contexto de projeto.
Fontes: https://agentsystems.blog/mem0-review · https://exabase.io/comparison/mem0-review

### Letta/MemGPT — memória como sistema operacional
Origem acadêmica (UC Berkeley, 2023): contexto virtual, o modelo gerencia a própria memória com function calls, aviso a ~70% da janela e flush com resumo recursivo. Hoje o produto é Letta Code (TypeScript, Apache-2.0) com MemFS: repositório git de Markdown por agente, raiz sempre no prompt, subpastas sob demanda, cada edição é commit, subagentes de "dreaming" consolidam. Servidor Python antigo arquivado. Lição: limite por bloco e memória inspecionável valem mais que sofisticação; serviço pesado (Postgres) não combina com VPS gratuita.
Fontes: https://lucagattoni.github.io/knowledge-graph-tutorial/projects/letta/ · https://aiwiki.ai/wiki/letta

### Graphiti/Zep — fato tem data de validade
Grafo temporal: episódio bruto → entidades e fatos com janela de validade; fato novo invalida o antigo mantendo histórico e proveniência. Busca híbrida semântica+BM25+travessia. Zep Community Edition foi descontinuado em abril/2025; o open source é o Graphiti, e exige banco de grafo (Neo4j/FalkorDB) + LLM de extração. Pro Bigorna: copiar o modelo de dados (valid_from/valid_until/superseded_by), não a infraestrutura.
Fontes: https://agentsystems.blog/graphiti-review · https://lucagattoni.github.io/knowledge-graph-tutorial/projects/graphiti/

### Hindsight — consolidar crença, não só guardar fato
retain extrai e data fatos; worker consolida em observações (crenças com evidência); recall roda 4 estratégias em paralelo, funde com RRF, reranqueia e corta num orçamento de tokens; reflect raciocina em loop citando IDs. MIT, mas Postgres+pgvector e extração LLM em toda escrita. Lição: orçamento explícito no recall e camada de observação separada do fato bruto.
Fontes: https://agentsystems.blog/hindsight-review · https://www.diego-rodriguez.work/blog/hindsight-vectorize-agent-memory-2026-guide

### Cognee — grafo forte, ingestão cara
Transforma documentos/código/conversas em grafo consultável, com ontologia própria e modo local sem chave. Contra: ingestão consome muitos tokens (nota do próprio projeto: ~23–25× o corpus) e retorna contexto longo. Serve de referência de ontologia, não de economia.
Fontes: https://exabase.io/comparison/cognee-review · https://geekflare.com/open-source/cognee/

### Basic Memory — arquivo é a verdade
Markdown com frontmatter + wikilinks; SQLite/Postgres é só índice reconstruível; humano e agente editam os mesmos arquivos. Zero chamada de modelo própria. Licença AGPL-3.0: usar a ideia, não embutir o código num produto sem abrir o seu.
Fontes: https://docs.basicmemory.com/reference/technical-information · https://lucagattoni.github.io/knowledge-graph-tutorial/projects/basic-memory/

### Holographic (Hermes) — o mais barato que funciona
Provider local do Hermes (MIT): SQLite único, FTS5 com stemming/n-gramas, entidades com aliases, HRR (representações holográficas reduzidas, Plate 1995) como sinal de recuperação sem modelo, trust score (+0,05 útil / −0,10 inútil, abaixo de 0,3 não recupera), histórico versionado por fato (mudou/corrigiu/encerrou/esqueceu são operações distintas) e injeção de poucos fatos por turno. Por padrão: sem chave, sem rede, sem chamada de modelo; extração automática desligada. É o desenho mais próximo do que o Bigorna precisa, e já é o que o Lucas usa no Hermes.
Fontes: https://aiagentmemory.org/articles/llm-holographic-memory/ · https://drydock.si/guides/best-hermes-agent-memory-provider · https://en.itparty.club/blog/hermes-agent-holographic-memory-plugin

### sqlite-vec — vetor sem sair do arquivo
Extensão em C, sem dependências, MIT/Apache-2.0, projeto Mozilla Builders. Pre-v1 (quebras esperadas) e ritmo de release lento; existem forks comunitários ativos. Usar como etapa 2: só quando busca por palavra falhar em paráfrase de forma mensurável.
Fontes: https://github.com/asg017/sqlite-vec · https://builders.mozilla.org/project/sqlite-vec/

### Rust: Pamet, HaroMemory, mcp-memory, local-memory
- **Pamet**: event-sourced, regra determinística de escrita (store/merge/supersede/skip/review) com log de resultado, SQLite+sqlite-vec+FTS5 fundidos por RRF, embedder ONNX local congelado, zero rede. O mais alinhado filosoficamente ao Bigorna. Fonte: https://bits.llm.kaveenk.com/article/51f7430d1b5bf385b07298a0
- **HaroMemory**: aposta contra vetor — texto estruturado em 3 camadas, prefixo append-only para aproveitar KV-cache do provedor. Benchmarks auto-reportados, projeto pequeno/novo; tratar como hipótese interessante. Fonte: https://github.com/harlliu/HaroMemory
- **mcp-memory**: binário Rust único + SQLite WAL, grafo + semântica, MCP. Fonte: https://github.com/corporatepiyush/mcp-memory
- **local-memory** (MIT): SQLite+sqlite-vec+FTS5, embedding via llama.cpp local, zero rede após download. Fonte: https://crates.io/crates/local-memory

### Blogs/comunidade (Reddit não rendeu solução específica verificável)
- Três camadas sem vetor: log bruto append-only → resumos episódicos periódicos → contexto de trabalho (últimos resumos + eventos recentes), FTS5 para busca; autor relata contexto mediano −61% (12,4k→4,8k tokens). https://amtocsoft.blogspot.com/2026/06/agent-memory-without-vector-database.html
- Markdown primeiro, FTS5 depois, embedding só quando a paráfrase falhar; chave estável que sobrescreve em vez de acumular; guardar data e motivo. https://sumguy.com/agent-memory-without-vector-db/
- Orçamento de contexto: pré-filtrar localmente (TF-IDF/vetor) corta ~90% do custo em vez de despejar histórico. https://dariocositore.com/blog/ai-agent-memory-architecture/

## Recomendação pro Bigorna (em etapas)

1. **Etapa 1 — fato + FTS5 + trust (Holographic-like)**: tabelas do PRD ganham `valid_from`, `valid_until`, `superseded_by`, `trust`, `source_ref`. Escrita por ferramenta explícita do agente + regra determinística; injeção de no máximo ~5 fatos/turno dentro de orçamento; zero chamada de modelo.
2. **Etapa 2 — extração em background (mem0-like)**: job fora do caminho quente usa modelo gratuito via FreeLLMAPI para propor fatos (ADD/UPDATE/DELETE/NOOP) a partir de sessões encerradas; humano/agente aprova em lote. Nunca pagar extração no turno.
3. **Etapa 3 — consolidação (Letta/Hindsight-like)**: "dreaming" periódico gera resumo rolante + observações por projeto, com orçamento e citação dos fatos usados.
4. **Etapa 4 — vetor só se medir falta**: sqlite-vec + embedding local ou gratuito, busca híbrida FTS5+vetor com RRF; manter caminho zero-chave funcionando.
5. **Sempre**: prefixo de prompt estável (cache de KV), fato com data/motivo/proveniência, esquecer de verdade só sob pedido, e exportação legível (Markdown) da memória.
