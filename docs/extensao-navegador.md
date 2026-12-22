# Extensão de navegador do Bigorna

> Documento de conceito e arquitetura. Estado em 22/12/2026: **extensão v0.2.0 entregue com leitura local da aba ativada** (ativação por aba, selo de acesso, resumo/inspeção local, histórico e privacidade), **ainda sem login, sem sinal para o Supabase e sem conexão com a VPS/daemon Rust**. Login + sinal de ativação são a próxima fase (ver seção 6.1).
> Objetivo: permitir que o Bigorna enxergue e opere uma aba do navegador do usuário, com consentimento explícito, para depuração, leitura de DOM, testes e automação assistida.

## 1. Conceito

A extensão do Bigorna é um complemento de navegador (Chrome/Chromium primeiro; Edge e Brave herdam quase tudo) distribuído a partir do site do projeto:

1. No site do Bigorna (`bigorna.coreapp.workers.dev`), uma seção **Extensão** oferece o download (link para a Chrome Web Store quando publicada; `.zip` para instalação manual em modo desenvolvedor enquanto isso).
2. Ao instalar, a extensão abre uma tela de **login na conta Bigorna** (a mesma conta do front-end, autenticada via Supabase Auth).
3. Depois do login, aparece uma **caixinha "Ativar nesta aba"** (toggle). Nada acontece antes disso.
4. Com a caixinha ativada **naquela aba**, o Bigorna passa a ter acesso de depuração a ela: ler o DOM, console, rede, tirar screenshot, clicar, preencher formulários e navegar — sempre sob comando do usuário na conversa com o agente.
5. Desativar a caixinha (ou fechar a aba) corta o acesso na hora.

A ideia central: **o navegador do usuário vira uma ferramenta do harness**, do mesmo jeito que hoje o Bigorna lê arquivos e roda comandos na VPS. A diferença é que a aba é do usuário, na máquina dele, já logada nos sites dele — por isso o consentimento precisa ser explícito, por aba e revogável a qualquer momento.

### Casos de uso previstos

- Depurar um site que o usuário está desenvolvendo (ler erros de console, inspecionar DOM, testar responsivo).
- Conferir visualmente um deploy ("abre aí e me diz se o menu quebrou").
- Preencher formulários repetitivos sob supervisão.
- Extrair conteúdo de uma página que exige login (o usuário já está logado; a extensão lê o que ele vê).
- Testes de regressão guiados pelo agente em sites do próprio usuário.

### Não-objetivos

- Não é um robô de navegação autônoma em segundo plano: sem a caixinha ativada, a extensão não lê nada.
- Não coleta histórico, favoritos, senhas ou dados de outras abas.
- Não contorna captcha, paywall ou qualquer proteção de sites de terceiros.
- Não substitui o navegador embutido de agentes genéricos: aqui quem manda é o usuário, na aba dele.

## 2. Como funciona tecnicamente

### 2.1. Peças da extensão (Manifest V3)

A extensão segue o **Manifest V3** (MV3), padrão atual e obrigatório da Chrome Web Store:

| Peça | Papel |
|---|---|
| **Service worker** (`background.js`) | Cérebro da extensão: mantém a conexão WebSocket com o daemon, gerencia o estado "ativado por aba", roteia comandos. No MV3 ele pode dormir; a conexão precisa de keep-alive/heartbeat e reconexão automática. |
| **Popup** (clique no ícone) | Tela de login, caixinha "Ativar nesta aba", status da conexão e botão de desligar tudo. |
| **Content script** | Injetado **só na aba ativada**: lê DOM acessível, destaca elementos, mostra o indicador visual de "Bigorna conectado". Não roda em nenhuma outra aba. |
| **Página de opções** | Conta logada, URL do daemon (padrão: VPS do usuário), permissões concedidas, botão "desconectar e apagar dados". |

### 2.2. Acesso de depuração: `chrome.debugger` + CDP

O coração técnico é a API **`chrome.debugger`**, que anexa o **Chrome DevTools Protocol (CDP)** a uma aba — o mesmo protocolo que o DevTools usa. Com ela o Bigorna pode, na aba ativada:

- `Runtime.evaluate` — executar JavaScript na página (ler DOM, estado da aplicação).
- `DOM.*` / `Accessibility.*` — árvore do documento e de acessibilidade (melhor que screenshot para o agente "enxergar" a página gastando poucos tokens).
- `Page.captureScreenshot` — screenshot quando o visual importa.
- `Input.*` — clique, digitação e rolagem sintéticos.
- `Network.*` e `Console`/`Log` — requisições, erros e logs do console.
- `Page.navigate` / `Page.reload` — navegar e recarregar.

Detalhes importantes do `chrome.debugger`:

- Ao anexar, o Chrome mostra uma **faixa visível** na aba ("Uma extensão está depurando este navegador" / *"started debugging this browser"*), com botão para cancelar. Isso é uma proteção do próprio Chrome e **não pode ser escondida** — é bom: o usuário sempre sabe que o Bigorna está conectado.
- Só **um** depurador por aba: se o usuário abrir o DevTools na mesma aba, um dos dois cai. A extensão deve tratar esse erro com mensagem clara.
- A permissão `debugger` é declarada no manifest e o Chrome avisa na instalação. É uma permissão forte; a justificativa na Chrome Web Store precisa ser explícita (ver seção 5).

Alternativa complementar: para leitura simples de DOM, o **content script** resolve sem CDP e com menos atrito. A arquitetura usa os dois: content script para o básico (DOM, destaque visual, indicador) e CDP quando precisa de console, rede, screenshot ou input sintético confiável.

### 2.3. Comunicação com o daemon na VPS

A extensão **não** fala direto com o modelo de linguagem. Ela fala com o **daemon do Bigorna na VPS**, que é quem conversa com o agente:

```
[ Aba ativada ] ⇄ chrome.debugger/CDP + content script
        ⇅
[ Service worker da extensão ] ── WebSocket (WSS/TLS) ──► [ Daemon Bigorna na VPS ]
                                                              ⇅
                                                  [ Agente / roteador maestro ]
```

- **Transporte**: WebSocket seguro (`wss://`) da extensão para o daemon, atrás de TLS (o mesmo domínio/endpoint HTTPS do harness, ex.: `wss://<vps>/api/extension`). Nunca WebSocket sem TLS fora de `localhost`.
- **Protocolo**: mensagens JSON com `id` de requisição/resposta, no espírito JSON-RPC: o daemon envia comandos (`dom.snapshot`, `console.tail`, `page.screenshot`, `input.click`, `page.navigate`…), a extensão executa na aba ativada e devolve o resultado. Eventos assíncronos (erro de console, navegação concluída) sobem como notificações.
- **Heartbeat e reconexão**: ping periódico; se a conexão cair, a extensão tenta reconectar com backoff e o popup mostra "desconectado". Se o service worker dormir (MV3), a reconexão acontece ao acordar.
- **Limites de payload**: snapshot de DOM e screenshot são grandes; o daemon deve pedir recortes (seletor CSS, região da tela) em vez da página inteira, alinhado à economia de tokens do PRD.

### 2.4. Autenticação

- Login com a **conta Bigorna via Supabase Auth** (e-mail/senha; o Supabase é só identidade, conforme o PRD). A extensão guarda o **JWT** de sessão no `chrome.storage.local` (nunca em arquivo público, nunca no código).
- Ao conectar no WebSocket, a extensão apresenta o JWT; o daemon valida a assinatura contra o Supabase e só aceita comandos para sessões do **mesmo usuário**.
- Token expirado → a extensão pede login de novo no popup; nada de guardar senha.
- "Sair" apaga JWT e estado local e encerra a conexão.

### 2.5. Estado por aba

- O estado "ativado" é **por aba** (`tabId`), guardado no service worker e refletido no ícone (badge "ON" só na aba ativa) e no indicador visual injetado na página.
- Fechar a aba, desativar a caixinha ou clicar em "cancelar" na faixa do Chrome encerra o anexo do depurador imediatamente.
- Trocar de aba não transfere a ativação: cada aba exige a caixinha marcada nela.

## 3. Permissões mínimas

Princípio: pedir o mínimo, explicar cada uma, e preferir permissões opcionais concedidas no uso.

| Permissão | Por quê | Observação |
|---|---|---|
| `debugger` | Anexar o CDP à aba ativada (console, rede, screenshot, input). | A mais forte; justificativa clara na loja. |
| `activeTab` | Acesso temporário à aba atual quando o usuário clica no ícone. | Evita pedir acesso a todos os sites. |
| `scripting` | Injetar o content script/indicador na aba ativada. | Combinada com `activeTab`. |
| `storage` | Guardar JWT de sessão e preferências localmente. | Sem sincronização em nuvem. |
| `tabs` (mínimo) | Saber qual é a aba ativa e seu título/URL para mostrar no popup. | Avaliar se `activeTab` basta na fase 1. |

**Não pedir**: `<all_urls>` como permissão permanente, `history`, `bookmarks`, `cookies`, `webRequest` amplo, `clipboardRead` permanente. Se um recurso futuro precisar de host permission para um site específico, usar **permissão opcional** (`optional_host_permissions`) pedida na hora, para aquele domínio, com explicação.

## 4. Segurança e consentimento

Regras inegociáveis, derivadas do PRD e do jeito que o Lucas trabalha:

1. **Só a aba ativa, só com a caixinha marcada.** Sem ativação explícita naquela aba, a extensão não lê DOM, não injeta script e não anexa depurador.
2. **Indicador visual sempre visível.** Faixa do próprio Chrome ao depurar + selo injetado na página ("Bigorna conectado nesta aba — clique para desligar") + badge no ícone.
3. **Desligar a qualquer momento.** Caixinha no popup, clique no selo, botão "cancelar" da faixa do Chrome ou fechar a aba cortam o acesso na hora, sem pedir confirmação.
4. **Nunca senhas.** A extensão não lê campos de senha, não captura credenciais digitadas e não exporta cookies. Se um comando do agente cair num campo de senha, a extensão recusa e avisa. Login em sites é sempre feito pelo usuário, com a extensão desativada ou sem ler o campo.
5. **Comandos destrutivos pedem aprovação.** Enviar formulário, comprar, apagar, publicar: o daemon mostra ao usuário o que vai fazer e só executa com o "sim" dele — mesmo padrão de aprovação de escrita do harness.
6. **Tudo registrado.** Cada comando executado na aba entra no log da sessão do Bigorna (o que foi lido, clicado, navegado), para auditoria posterior.
7. **Dados mínimos e locais.** JWT e preferências só no `chrome.storage.local`; conteúdo da aba só trafega para o daemon do próprio usuário, via WSS, e só o recorte pedido.
8. **Sem código remoto.** Nada de baixar e executar JavaScript de servidor (proibido no MV3 e má prática): toda a lógica da extensão vem no pacote revisado.
9. **Isolamento por usuário.** O daemon só roteia comandos para extensões autenticadas com o JWT do mesmo usuário da sessão.

## 5. Limites da Chrome Web Store

- **Revisão rigorosa para `debugger`**: extensões com essa permissão passam por revisão manual mais lenta e precisam de justificativa de uso único e claro ("depuração assistida da aba ativa, com consentimento, para o agente do próprio usuário"). Descrição, screenshots e política de privacidade precisam dizer exatamente isso.
- **Finalidade única**: a loja exige uma finalidade principal; nada de empacotar recursos alheios (bloqueador, VPN etc.) na mesma extensão.
- **Política de privacidade obrigatória**: página pública explicando o que é coletado (conteúdo da aba ativada, sob comando), para onde vai (daemon do usuário) e o que nunca é coletado (senhas, histórico, outras abas).
- **MV3 obrigatório** e proibição de código remoto; atualizações passam por nova revisão.
- **Taxa única de desenvolvedor** (US$ 5) para publicar; enquanto não publica, distribuição por `.zip` com instalação manual em modo desenvolvedor (o Chrome avisa, é esperado).
- **Sites restritos**: o Chrome não deixa anexar depurador em páginas internas (`chrome://`, Web Store) — a extensão deve avisar em vez de falhar em silêncio.
- Alternativas se a loja barrar: distribuição manual pelo site do Bigorna (`.zip` + instruções) e, depois, Edge Add-ons (regras parecidas).

## 6. Fases de implementação

### 6.1. Expectativa registrada pelo Lucas (22/12/2026) — login e sinal antes da VPS

Ao instalar a v0.2.0, o Lucas registrou que **esperava já encontrar a opção de login na extensão**, reaproveitando a mesma conta que ele já tem no site do Bigorna (Supabase Auth), junto do botão/caixinha de ativar. Na visão dele, essa parte **não precisa esperar a VPS nem o sistema em Rust ficarem prontos**:

1. **Login na extensão** com a conta do site (mesmo e-mail/senha do front-end, via Supabase Auth; a extensão guarda só o JWT de sessão, nunca a senha — ver seção 2.4).
2. **Botão de ativar manda um sinal para o Supabase**: ao ativar/desativar numa aba, a extensão grava esse estado (ex.: tabela `extension_presence`/`extension_signals` com `user_id`, aba/URL, `active`, timestamp), protegido por RLS para cada usuário só ver os próprios sinais.
3. **Por ora o sinal fica "nulo/vazio" do lado do consumo**: ninguém lê esse sinal ainda, e tudo bem — ele só registra presença/ativação. A leitura local da v0.2.0 continua funcionando como está.
4. **Quando a VPS e o daemon em Rust finalizarem**, o daemon passa a **consumir esse sinal**: sabe qual usuário está com a extensão ativa, em qual aba, e aí sim libera a visualização/interação com as páginas (WebSocket + CDP, seções 2.2–2.3), validando o JWT do mesmo usuário.

Ou seja: **login + sinal primeiro, consumo pelo Rust depois**. Isso desacopla a extensão do cronograma da VPS, valida o fluxo de conta de ponta a ponta cedo e deixa o terreno pronto para o daemon só "ligar a chave" quando existir. Esta é a **próxima fase da extensão**, antes da depuração completa da Fase 1.

Critério de pronto dessa fase: instalar a extensão, logar com a conta do site, ativar numa aba e ver o sinal de ativação gravado no Supabase (e removido/atualizado ao desativar ou fechar a aba), sem nenhum dado de página trafegando ainda.

### Fase 0 — Protótipo local (sem loja)

- Extensão MV3 mínima: popup com caixinha "Ativar nesta aba", badge e indicador visual. **Entregue na v0.2.0 (22/12/2026)**, ainda sem login — login + sinal no Supabase entram na fase da seção 6.1.
- Content script lê o DOM da aba ativada e devolve um snapshot enxuto (título, URL, texto principal, elementos interativos). **Entregue na v0.2.0, leitura 100% local.**
- WebSocket para um daemon de teste (pode ser local) com JWT validado. **Pendente**: depende da VPS/daemon Rust; até lá vale o sinal gravado no Supabase (seção 6.1).
- **Critério de pronto**: ativar numa aba, pedir "o que tem nesta página?" na conversa e receber o resumo; desativar e confirmar que nada mais é lido.

### Fase 1 — Depuração de verdade

- `chrome.debugger`/CDP: console (erros e logs), rede (requisições com status), screenshot e snapshot de acessibilidade.
- Comandos de ação com aprovação: clicar, preencher (exceto senha), navegar, recarregar.
- Log de comandos na sessão; tratamento de conflito com DevTools aberto.
- **Critério de pronto**: depurar um site real do usuário (ex.: conferir um deploy e achar um erro de console) de ponta a ponta.

### Fase 2 — Publicação e polimento

- Política de privacidade, página da extensão no site do Bigorna com download e instruções.
- Submissão à Chrome Web Store com justificativa da permissão `debugger`; `.zip` manual como alternativa permanente.
- Página de opções completa (conta, daemon, apagar dados) e acessibilidade do popup.
- **Critério de pronto**: extensão instalável por um terceiro seguindo só as instruções do site.

### Fase 3 — Expansões possíveis (só com demanda real)

- Firefox (APIs parecidas, mas `debugger`/CDP não existe igual; exigiria caminho próprio via `devtools` APIs — avaliar custo).
- Gravação de passos ("repete o que eu fiz") e testes guiados reutilizáveis.
- Permissões opcionais por domínio para fluxos recorrentes, sempre pedidas na hora.

## 7. Decisões em aberto

- **Endpoint do daemon**: subdomínio próprio com TLS na VPS ou túnel (ex.: Cloudflare Tunnel) apontando para o daemon local da VPS. O front-end já prevê `HARNESS_API`; a extensão usa o mesmo host, caminho `/api/extension`.
- **Formato do snapshot de DOM**: começar simples (texto + interativos) e refinar com o uso, medindo tokens por leitura.
- **Nome na loja**: "Bigorna — depuração assistida" (confirmar disponibilidade na submissão).

---

*Relacionado: `docs/decisoes-de-arquitetura.md` (VPS primeiro, Supabase só auth, SQLite na VPS), `docs/memoria-persistente.md` e o PRD do harness.*
