# As 10 maiores empresas/organizações com harnesses open source

Pesquisa de 22/12/2026 para o Bigorna. Critério: empresa/organização grande com projeto open source focado em harness/framework de agente no GitHub.

| # | Empresa/organização | Projeto | O que promete | Etapa | Licença | Linguagem |
|---|---|---|---|---|---|---|
| 1 | OpenAI | Codex CLI | Agente de código no terminal, sandbox por padrão, binário nativo leve | Ativo, releases várias vezes por semana (0.179 em dez/2026) | Apache-2.0 | Rust |
| 2 | Anthropic | Claude Agent SDK + MCP | O harness do Claude Code como biblioteca; MCP como padrão aberto de ferramentas | SDK pré-1.0; Claude Code em si é proprietário | MIT (SDK Python) / termos comerciais (TS e binário); MCP aberto | Python, TypeScript |
| 3 | Block → AAIF (Linux Foundation) | Goose | Agente local agnóstico de modelo, MCP nativo, CLI + desktop | Ativo, governança neutra desde 2026 | Apache-2.0 | Rust (+TS no desktop) |
| 4 | Microsoft | Agent Framework (sucessor do AutoGen) | Framework enterprise multiagente, APIs estáveis e suporte longo | Ativo; AutoGen arquivado | MIT | Python, .NET |
| 5 | Google | Gemini CLI + ADK | Agente de terminal com Gemini; ADK code-first multi-linguagem | Gemini CLI ativo mas focado enterprise; ADK 2.x ativo | Apache-2.0 | TypeScript; ADK Python/Go/Java/Kotlin/TS |
| 6 | Amazon (AWS) | Strands Agents | SDK/harness de produção, qualquer modelo/nuvem, controles de ciclo de vida | Python/TS maduros; Rust em developer preview | Apache-2.0 | Python, TypeScript, Rust (preview) |
| 7 | Meta | Llama Stack (agora OGX) | APIs padronizadas de inferência, RAG, agentes e segurança | Ativo, renomeado OGX em 2026, v2.0 | MIT | Python |
| 8 | DeepSeek | DeepSeek Harness (dsh) | "Tudo é plugin": loop, ferramentas, sessão e UI trocáveis | Developer preview, breaking changes avisadas | MIT | TypeScript/Node |
| 9 | Alibaba (Qwen) | Qwen Code | Agente de terminal/editor/desktop multimodelo, sem lock-in | Ativo; 1.0 em preview | Apache-2.0 | TypeScript |
| 10 | ByteDance | Trae Agent | Agente de engenharia de software transparente e modular, amigo de pesquisa | Em desenvolvimento ativo, sem releases marcadas | MIT | Python |

Menção honrosa: LangChain Inc. (LangGraph/Deep Agents, MIT, Python/TS) não é "gigante" de tecnologia, mas é a maior empresa dedicada a framework de agente; o Deep Agents é literalmente um harness pronto sobre o LangGraph.

## O que isso significa pro Bigorna

1. **Rust é a linguagem dos harnesses sérios de terminal**: OpenAI reescreveu o Codex em Rust, Goose nasceu em Rust, AWS está trazendo o Strands pra Rust. O Bigorna está no caminho que as grandes escolheram pra performance e binário único.
2. **Licença permissiva é o padrão**: Apache-2.0 e MIT dominam. Apache-2.0 protege melhor em patente; vale considerar pro Bigorna em vez de MIT puro.
3. **Agnóstico de modelo vence no open source**: Goose, Strands, Qwen Code e ADK prometem qualquer provedor. Quem amarra no próprio modelo (Claude Code, Gemini CLI) mantém o harness fechado ou enterprise. O Bigorna com FreeLLMAPI está do lado certo.
4. **MCP virou o padrão de ferramentas**, mas as grandes também mantêm ferramentas nativas rápidas. Pro Bigorna: nativas primeiro, MCP depois, como já decidido.
5. **Governança importa**: Block doou o Goose pra fundação neutra; Microsoft arquivou o AutoGen e trocou de framework. Projeto de uma empresa só pode mudar de rumo; documentar decisões no Git, como o Bigorna faz, é a defesa.
6. **Preview honesto**: DeepSeek e Qwen marcam preview e avisam breaking changes. O Bigorna deve fazer o mesmo nas primeiras versões.
7. **Ninguém resolveu memória persistente boa e barata**: é a queixa comum e o diferencial que o PRD do Bigorna ataca com SQLite + resumo rolante + orçamento de tokens.

## Fontes
- Codex CLI: https://en.wikipedia.org/wiki/Codex_CLI e https://www.harness-hub.org/projects/codex
- Goose: https://en.wikipedia.org/wiki/Goose_(AI_agent)
- Microsoft AutoGen/Agent Framework: https://github.com/microsoft/autogen
- Google ADK: https://github.com/google/adk-python ; Gemini CLI: https://github.com/google-gemini/gemini-cli
- AWS Strands: https://github.com/strands-agents/harness-sdk
- Meta Llama Stack/OGX: https://freakyjolly.com/llama-stack-tutorial/
- DeepSeek Harness: https://github.com/deepseek-ai/deepseek-harness
- Alibaba Qwen Code: https://github.com/QwenLM/qwen-code
- ByteDance Trae Agent: https://github.com/bytedance/trae-agent
- Anthropic Agent SDK/MCP: https://better-design.com/blog/claude-code-open-source
- LangChain/LangGraph: https://github.com/langchain-ai/langgraph
