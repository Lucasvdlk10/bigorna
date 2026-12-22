# Bigorna

Harness de agente nativo em Rust, open source, multiplataforma e agnóstico de modelo.

## Premissa
- Leve, rápido e com baixo consumo de memória
- Loop de agente com ferramentas determinísticas e aprovação do usuário
- Memória persistente em SQLite (WAL), isolada por projeto
- Continuidade de sessão na troca de modelo
- Roteamento por tarefa com fallbacks entre provedores
- Desenvolvimento e testes locais; produção futura em VPS Linux 24/7
- Frontend web na Cloudflare e autenticação via Supabase (etapas futuras)

## Regras do projeto
- Nenhum segredo, chave de API ou dado pessoal no repositório
- Uma etapa por commit, com revisão antes da próxima
- Começar pelo loop CLI local; frontend, áudio e maestro vêm depois
- Segurança primeiro: workspace isolado, sem acesso fora do projeto

## Status
Em concepção. PRD em elaboração, código ainda não iniciado.
