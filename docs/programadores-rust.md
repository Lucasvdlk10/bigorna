# Programadores famosos em Rust — essência e regras pro Bigorna

Pesquisa de 22/12/2026. Dez nomes, repos mais acessados, e o que cada um ensina de estratégia/tática de código.

## 1. Andrew Gallant (BurntSushi) — ripgrep, regex, xsv
Repo: ripgrep (~71k stars). README abre com pitch e anti-pitch, benchmarks honestos com aviso de que um benchmark só não basta, defaults inteligentes (respeita .gitignore, ignora binário/oculto) com escape (`-uuu`).
Essência: performance medida, não afirmada; decomposição limpa (Matcher/Searcher/Sink); caminho rápido barato antes do caro (literal antes de regex); default seguro, rápido é opt-in.

## 2. David Tolnay (dtolnay) — serde, syn, anyhow, thiserror
Repos: serde/serde_json, syn, anyhow, thiserror — bilhões de downloads. README do anyhow é curto, exemplo primeiro, e compara com alternativas (failure, thiserror) dizendo quando NÃO usar.
Essência: API mínima e óbvia; erro tipado em biblioteca (thiserror), erro com contexto em aplicação (anyhow); documentação que ensina a escolher, não só a usar. Alerta: concentração num mantenedor só é risco de supply chain.

## 3. Aleksey Kladov (matklad) — rust-analyzer
Repo: rust-analyzer. Defende ARCHITECTURE.md curto ao lado do README: codemap, invariantes, fronteiras entre crates, só o que muda pouco.
Essência: arquitetura documentada em invariantes ("syntax não conhece LSP", "parser nunca falha"); núcleo sem IO, entradas explícitas; computação sob demanda e incremental.

## 4. withoutboats — futures, design do async/await
Contribuiu pro futures e pro desenho do async Rust; blog de referência em design de linguagem.
Essência: pensar o modelo antes da sintaxe; concorrência intra-task vs multi-task; futures preguiçosas permitem emprestar dados; spawn como padrão seguro, join/select com cuidado (starvation/deadlock).

## 5. David Peter (sharkdp) — bat, fd, hyperfine
Repos: bat (~62k), fd (~45k), hyperfine (~29k). READMEs com demo visual, features, uso e instalação em todos os gerenciadores.
Essência: ferramenta Unix clássica refeita com UX moderna; defaults sensatos; hyperfine ensina medir com estatística, warmup e outliers — nunca confiar numa medição só.

## 6. Carl Lerche (carllerche) — Tokio, mio, tower
Repo: tokio. README promete fast/reliable/scalable, exemplo colável, política de MSRV e LTS explícitas.
Essência: runtime enxuto, backpressure e cancelamento como cidadãos de primeira classe; feature flags pra não pagar pelo que não usa; estabilidade declarada com números.

## 7. Sean McArthur (seanmonstar) — hyper, reqwest, warp
Repos: hyper (~16k), reqwest (~12k). Separação clara: hyper é bloco de construção baixo nível, reqwest é cliente pronto com baterias.
Essência: duas camadas — núcleo pequeno e correto, camada ergonômica por cima; quem quer controle usa o núcleo, quem quer resultado usa a camada pronta.

## 8. Amos Wenger (fasterthanlime) — facet, artigos
Conhecido pelos artigos longos de engenharia Rust (build lento, sans-io, async).
Essência: escrever o porquê em profundidade; sans-io (lógica separada de IO, testável); tempo de compilação é custo real de arquitetura, proc-macro pesada cobra juros.

## 9. Jane Lusby (yaahc) — color-eyre, eyre
Repo: color-eyre. Relatório de erro bonito, com sugestão, seções customizadas e níveis de verbosidade.
Essência: erro é interface com o usuário; mensagem com contexto e próximo passo; detalhe sob demanda (minimal/short/full), não despejado sempre.

## 10. Niko Matsakis (nikomatsakis) — borrow checker, Polonius
Lidera o desenho do borrow checker (NLL, Polonius). Blog "smallcultfollowing" documenta o raciocínio.
Essência: regra central simples (mutação xor compartilhamento) da qual tudo deriva; diagnóstico bom é parte da feature, não enfeite; formalizar antes de estabilizar.

## Regras práticas pro Bigorna
1. README com pitch, anti-pitch, exemplo rodável e instalação — antes de qualquer feature nova.
2. ARCHITECTURE.md curto com codemap e invariantes; revisar 2x por ano, não sincronizar com cada commit.
3. Núcleo sem IO (sans-io): loop e memória testáveis sem rede; IO nas bordas.
4. Erros: thiserror nos crates internos, anyhow/contexto na borda; mensagem pro usuário com próximo passo, detalhe sob demanda.
5. Performance só com medição: hyperfine/benchmark repetido, warmup, outlier; um número só não prova nada.
6. Default seguro e barato; rápido/perigoso é opt-in explícito (ex.: ferramenta que escreve pede aprovação).
7. Caminho barato antes do caro: filtro simples antes de modelo grande, cache/resumo antes de contexto inteiro.
8. Async: spawn por padrão, timeout e cancelamento sempre, cuidado com select/join e starvation.
9. Feature flags enxutas: não compilar o que a VPS não usa; cuidar do tempo de build.
10. Duas camadas: núcleo pequeno e correto + camada ergonômica (CLI/front) por cima.
11. Invariantes escritos e testados (ex.: "sessão não perde contexto ao trocar modelo", "nada escreve fora do workspace").
12. Não depender de um mantenedor/crate único sem plano B; preferir crates consolidadas e licença permissiva.

## Fontes
- https://burntsushi.net/ripgrep/
- https://github.com/dtolnay/anyhow?ref=discovery.dev
- https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html
- https://Rust-analyzer.github.io/book/contributing/architecture.html
- https://matklad.github.io/2024/09/24/watermelon-operator.html
- https://github.com/sharkdp/hyperfine
- https://github.com/tokio-rs/tokio
- https://github.com/seanmonstar/reqwest
- https://docs.rs/color-eyre/0.5.4/color_eyre/
- https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html
