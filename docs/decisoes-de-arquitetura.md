# Bigorna — decisões de arquitetura (22/12/2026)

Registro das decisões tomadas antes de programar, para não perder os conceitos.

## Visão
- Harness de agente nativo em Rust, open source, multiplataforma e agnóstico de modelo.
- PRD completo é o mapa do produto; implementação em etapas pequenas, um commit por etapa, com revisão antes da próxima.

## Ordem de construção
1. Foco inicial: rodar na VPS (Oracle Cloud free tier, Linux ARM, 24/7).
2. Desenvolvimento e testes no PC local; só subir para a VPS o que estiver estável.
3. Versões Windows e Linux desktop depois que o núcleo estabilizar na VPS.

## Infraestrutura alvo
- VPS Oracle Cloud gratuita: harness Rust + FreeLLMAPI em Docker na mesma máquina.
  - FreeLLMAPI é leve (roteador; quem processa são os provedores gratuitos), harness Rust também; juntos não extrapolam o free tier.
  - FreeLLMAPI escuta apenas localmente na VPS, nunca exposto à internet aberta; acesso externo só pelo harness com login.
- Frontend web na Cloudflare (login, chat, áudio, configurações) — etapa futura.
- Supabase apenas para autenticação/identidade; memória e sessões em SQLite (WAL) na VPS, isoladas por projeto.
- Kaggle não serve como VPS: sessão temporária, fila e limite de horas; útil só como fonte de modelo gratuito quando a fila anda.

## Conceitos que não podem se perder
- Continuidade de sessão na troca de modelo: histórico canônico desacoplado do formato de cada provedor; working set neutro com fatos fixados, resumo rolante e últimas mensagens dentro do orçamento de tokens.
- Roteamento por tarefa com maestro classificador e fallbacks ordenados; registrar qual modelo respondeu e por quê.
- Otimização de tokens: skills sob demanda, compactação de saídas longas de ferramentas, orçamento explícito por sessão.
- Workspace isolado por projeto, sem acesso fora dele; entrega de artefatos .zip com hash e expiração.
- Nenhum segredo, chave de API ou dado pessoal no repositório público; segredos só em variáveis de ambiente na VPS.
- Ferramentas determinísticas com aprovação do usuário para ações que escrevem/executam.

## Desenvolvimento econômico
- Código nasce local (Windows) e compila para Linux ARM da VPS; Rust é multiplataforma, testar local e publicar binário.
- SDD dividido em blocos; programar um bloco por vez, commit pequeno, revisão antes do próximo, para economizar tokens do modelo programador.
