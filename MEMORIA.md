# MEMÓRIA OPERACIONAL — Cara Core Retrô

> Registro datado do portal `caracore-retro` (retro.caracore.com.br): publicações verificadas, estado de cada artigo recente, histórico da esteira e do corte de automações. **Arquivo de registro, não de instrução** — as regras de operação estão em [`AGENTS.md`](AGENTS.md) e as cercas inegociáveis em [`GUARDRAILS.md`](GUARDRAILS.md).

> **Origem:** migrado em 15/12/2026 de `.cursor/rules/project-memory.mdc` (formato `.mdc` com frontmatter de IDE, removido). As seções de regra daquele arquivo — repositório e papel, relação com o ecossistema, convenção de artigos e catálogo, categorias visuais, ciclo de publicação e portão de CI/CD — passaram a viver no `AGENTS.md`. Nada foi apagado: o que era regra foi movido, o que era registro ficou.

**Última atualização desta memória:** 2026-12-18

## Migração de autoria de produto — Caracol Lab (18/12/2026)

- **O que foi:** o sufixo de marca de produto no `<title>` e no `"name"` do JSON-LD WebPage, mais a hashtag do `hash-box`, passou de «Cara Core» para «Caracol Lab» em **17** artigos — 77, 81, 83, 90, 91, 92, 93, 94, 96, 100, 102, 105, 106, 111, 112, 113 e 140. Commit **`80287be`** (pai `c5f53f8`), **17** arquivos, **51** inserções / **51** remoções, **3** linhas por arquivo; o separador de cada título foi preservado (`—` ou `|`), mudando só o token da marca.
- **Convenção lida, não inventada:** `caracore-ete/docs/index.html` (repositório irmão, em somente leitura) já usa título com `| Caracol Lab` e rodapé «Caracol Lab Escola e Aprendizado, marca educacional da Cara Core Informática» — sub-marca educacional; a titularidade da empresa não muda.
- **O que não foi tocado:** `og:title`, `twitter:title` e o `headline` do BlogPosting (que não carregam sufixo), os **7** artigos corporativos (76, 78, 82, 84, 85, 86, 117), rodapé jurídico, logo, LinkedIn, `suporte@caracore.com.br`, canonical, `sitemap.xml`, `og:site_name` e o publisher do blog. Zero linha de CSS.
- **Publicação:** push em fast-forward `c5f53f8..80287be`, sem `--force`; `ls-remote` == HEAD; **0** etiquetas e **0** releases. O run `50333781115` (`pages-build-deployment`) fechou `build` + `deploy` **success** em 16:06:27Z e `pages/builds/latest` = **built**. Prova dos bytes: os **17/17** artigos servidos com `?v=80287be` responderam **200** com sha256 **igual ao blob** do commit, **0** divergentes. No corpo do artigo 113: «Caracol Lab» **2**, `#CaracolLab` **1**, `#CaraCore` **0**, com `og:site_name`, rodapé, `suporte@` e canonical intactos.
- **Portões medidos antes do commit:** `tools/validate_site.py` **963** APROVADO sem avisos; `tools/validate_social_metadata.py` **OK: 154 URLs; 152 BlogPosting; 154 WebPage**; `test_blog.py` **363** PASSED / **0** FAILED; `git diff --check` exit 0. Higiene dos 17 arquivos: LF, CR **0**, sem BOM, U+FFFD **0**.
- **A esteira ficou vermelha por corrida de artefato, não pelo conteúdo:** o run `50333783213` (`Deploy GitHub Pages`, push) fechou `validate` **success** e `publish-linkedin` **skipped** (a mensagem leva `[skip linkedin]`), mas o passo «Deploy to GitHub Pages» caiu com `Found 0 artifact(s)` — o artefato `github-pages` (**453.687.746 B**, 16:06:05Z) existia e o passo «Upload artifact» fechara `success`; a leitura de metadados aconteceu 0,15 s depois do upload. O rerun `--failed` (tentativa **2**) caiu por **causa nova**: `Found 2 artifact(s)` / «Multiple artifacts named "github-pages" were unexpectedly found», porque o rerun reenviou o artefato para o mesmo run (id `17243016816` de 16:06:05Z e id `17245140775` de 16:22:09Z). Estado final de `50333783213`: **completed / failure**, tentativa 2. O site está publicado e conferido; o vermelho é de contabilidade do run.
- **Remédios em aberto, decisão do dono:** apagar o artefato duplicado mais velho (`17243016816`) pela API e rerunar, ou disparar `workflow_dispatch` no mesmo SHA. O segundo **não** é inerte: `deploy.yml:75` faz o job `publish-linkedin` rodar em `workflow_dispatch`, então ele encostaria na rede social. Nada foi apagado nem disparado nesta passada.
- **Decisões que ficam em aberto (sem regra no repositório, não por esquecimento):** **T3–T6**, a atribuição de produto no corpo — os 7 artigos corporativos da lista citam produto só em nível de portfólio, e as atribuições genuínas estão em linhas de artigos fora da lista (`81:108`, `83:108`/`:125`, `96:97`, `100:183`/`:235`, `105:170`); **T8** — `docs/feed.xml:1698` é a descrição do artigo **82** (corporativo), com truncamento pré-existente («da Cara»), e **0** itens dos 17 artigos mencionam a marca em `<title>` ou `<description>`; **T9** — `docs/index.html` não tem cartão de produto com marca de autoria, e as tags `caracore` que existem são tags de **filtro** sem chip correspondente (renomeá-las orphanaria o filtro); **R1/R3/R4** — URLs de portais, ledgers e cronogramas históricos e os arquivos de «Área 51» seguem fora. Os artigos **77** e **105** misturam Reino OIDC (dentro) com Área 51 (fora) nas mesmas frases; só o sufixo de marca foi trocado.
- **Censo de cobertura medido:** **37** artigos citam ao menos um dos quatro produtos; **17** migrados; **12** fora da lista e **7** corporativos ainda carregam o sufixo curto da empresa. «Reator 4.0» não existe no repositório — há «BioReator 4.0» e «BioReator Community 1.0.0». Os «23 arquivos de Área 51» do despacho medem **19** arquivos de artigo.
- **Vigilância em `tools/social_metadata.py` (para despacho futuro em `tools/`; nada alterado aqui):** o raspador de sufixo em **`:68`** — `re.sub(r"\s+[|—-]\s+(Cara Core|Cara Core Informática)$", "", result)` — **não conhece «Caracol Lab»**, e `tools/` inteiro tem **0** ocorrências da palavra. A função `title()` (**`:63`**) alimenta `heading` (**`:236`**), que o regenerador escreve em `og:title` (**`:167`**) e `twitter:title` (**`:176`**), além de `page_title()` (**`:237`** e **`:270`**). Se o `main()` (**`:292`**, que reescreve o `<head>` com `path.write_bytes` em **`:289`**) rodar sobre os 17 artigos, o sufixo `— Caracol Lab` **sobreviveria** ao corte e entraria em `og:title`/`twitter:title`, que hoje não carregam sufixo. **Nenhum portão pega isso:** `tools/validate_social_metadata.py` não importa `social_metadata` (importa só `html`, `json`, `re`, `struct`, `ET`, `Path` e `urlparse`), então o verde de 154/152/154 não exercita o raspador. O item é latente, não quebrado.

## Desacoplamento de ferramenta — 15/12/2026

- **O que havia:** instrução dividida em quatro casas — `.cursor/rules/project-memory.mdc`, `.agents/AGENTS.md` (roteiro de homologação em navegador), `.github/copilot-instructions.md` e `.github/agents/qa-homologacao.agent.md` (perfil `QA — Homologação do Site`). Uma ferramenta nova começava do zero.
- **Onde está agora:** `AGENTS.md` (raiz) é o manual completo e neutro — 14 seções, 16.940 B; `GUARDRAILS.md` ganhou as seções 8 a 11 (arquivo aberto, proibições editoriais, superfície publicada × de trabalho, registro e verdade) e tem 6.917 B; `MEMORIA.md` é este registro — arquivo de memória, não de regra. O `.mdc` comitado media **211** linhas / **21** seções `##` (remedido em `git show HEAD:.cursor/rules/project-memory.mdc`); o arquivo que fatiei carregava por cima as correções do artigo 152 feitas nesta mesma passada, e o corte deu **22** seções: **16** de registro ficaram aqui, **6** de regra subiram para o manual.
- **Prova de não-perda:** o script conferiu linha a linha — cada linha não-vazia do `.mdc` tinha de aparecer em `MEMORIA.md` ou no bloco de regras movido. Saíram **11** sem par, todas explicadas: o título e a linha «Atualizado:» (reescritos no cabeçalho novo), a linha do repo com `D:\dev\…` e os dois caminhos absolutos `D:\dev\caracore-site\docs\…` (trocados por referência de repositório), a frase «os 23 `docs/facebook/*.html`» (corrigida para **21**, recontado) e **5** títulos de seção reemitidos na junção.
- **Contagens remendidas no lugar:** `docs/facebook/*.html` **23 → 21**; `pytest -q` **7 → 13** coletados; `test_blog.py` **357 → 363** PASSED — as duas últimas medidas nesta passada.
- **Removido:** `.cursor/` e `.agents/` saíram do índice (`git rm`) e do disco; `.github/copilot-instructions.md` e `.github/agents/qa-homologacao.agent.md` ficaram como ponteiros de **3 linhas de texto** cada (5 e 8 linhas com cabeçalho e frontmatter), porque o GitHub só descobre instrução por esses caminhos fixos. `.gitignore` passou a nomear `__pycache__/` e `.pytest_cache/` (antes a segunda só sumia porque o pytest escreve `.gitignore` dentro dela) e documenta o efeito colateral do `*.txt` sobre os prompts.
- **Portões nesta data, com o lote aplicado:** `tools/validate_site.py` → **963** verificações, APROVADO sem avisos, exit 0; `tools/validate_social_metadata.py` → **154** URLs / **152** BlogPosting / **154** WebPage, exit 0; `test_blog.py` → **363** PASSED e ALL ACTIVE BLOG FILES PASSED, exit 0; `git diff --check` → exit 0 no índice e na árvore. Higiene dos sete arquivos tocados: BOM **0**, CR **0**, U+FFFD **0**.
- **Visibilidade, declarado:** o repositório é público e o `.mdc` já estava rastreado, então a memória não ganhou segredo nenhum — mas ganhou destaque: `AGENTS.md` e `MEMORIA.md` ficam na raiz e são a primeira coisa que um visitante lê. URN do autor, IDs de página e SHAs de bancada continuam sendo fatos públicos de superfície pública; chave nenhuma vive em arquivo — só nos secrets do GitHub.
- **Fora deste lote:** nada foi comitado nem empurrado. Os ponteiros podem ser apagados por decisão do dono sem perder regra nenhuma.

## Facebook — automação cortada em 24/11/2026

- **Decisão do dono:** as chamadas do Facebook passam a ser agendadas **à mão nas ferramentas da Meta** (Business Suite / Planejador da Página Cara Core Informática, id `1657316127663973`). Nada neste repositório chama a Graph API.
- **Removido no commit `6f26d38`** (terça 24/11, 09h29 de Brasília, já no remoto): `facebook.yml`, `facebook-publish-article.yml`, `facebook-diagnostics.yml`, os 4 `tools/facebook_*`, os 4 `test_facebook_*` da raiz e os 17 JSONs `facebook_campaign_article_*.json`. Prova do corte limpo: zero import órfão, `tools/validate_site.py` com 945 verificações aprovadas, testes restantes 2/2.
- **Credencial e ambientes apagados:** `facebook` e `facebook-auto` deletados às 09h50, com o `FACEBOOK_PAGE_TOKEN` de cada um. Não há cópia local da chave. A cadência nunca estreou: o workflow tinha `total_count` de runs = 0, inclusive no gatilho das 06h de terça 24/11; não existem `a149` nem `a113`.
- **Refs de reserva apagadas** às 09h48 (`a107`–`a112` e `a148`); os sete commits recriam-se pelos shas de `ARQUIVO_FACEBOOK.md` enquanto o `gc` não os coletar.
- **Dentro da Meta, nada foi cancelado — e não precisava:** as sete campanhas já confirmadas (26/11, 01/12, 03/12, 08/12, 10/12, 15/12 e a reserva `a148`) **vão ser publicadas** nas datas próprias. Decisão do dono em 24/11/2026: publicar, só não mais por esta automação. Quem lança cada publicação em `facebook_publication_history.json` passa a ser o dono, à mão, com link e data reais.
- **Preservar como registro, não como automação:** `facebook_publication_history.json` e os **21** `docs/facebook/*.html` (recontado em 15/12/2026; o registro dizia 23) + `sala-theme-facebook.css` (páginas do site; apagá-las quebra link).
- **Regras antigas, textos removidos do `README.md` e desta regra, e medições da semana:** `ARQUIVO_FACEBOOK.md` na raiz do repo. Não executar nada desse texto: máquina morta.

## SEO publicado — 19/11/2026

- Commit `7016f65` publicado; deploy `44611247538` e Pages `44611247365` concluídos com sucesso.
- Sitemap público: 150 URLs. O artigo 148 (`2027_09_07_article_148.html`) responde HTTP 200, declara `datePublished` `2027-09-07` e sua imagem responde HTTP 200.
- Os jobs pós-deploy do LinkedIn terminaram sem novas postagens; Facebook não foi acionado.
- Registro completo do alinhamento entre os três sites: `caracore-site/docs/INDEXACAO_SEO.md`.

## Artigos Recentes — Outubro/2027

### Artigo 152 (07/10/2027) — A etiqueta e a plaina
- **Ficheiro:** `2027_10_07_article_152.html`
- **Tema:** parecer de estado de três produtos pequenos, com a régua da casa (**estado antes do adjetivo**: publicado / recém-saído / em lançamento com data / em obra). Corrigida em 15/12/2026 após o laudo do Retro Validator, em dois pontos. (1) **Nomenclatura** — vale a convenção dos repositórios: **Gaspar** é o programa do computador (`caracore-mascote`, Python/Tkinter; 1.7.4 publicado, 2.0.0 na bancada) e é nele que mora o fantasma verde-limão da tela; **Gasparzinho** é o aplicativo do celular (`caracore-gasparzinho`, pacote 2.0 fora do rascunho em 13/12/2026). Título, h1, card do índice, feed e post deixaram de chamar o mascote de Gasparzinho; o artigo 151 já usava os dois nomes nesses papéis, então não há colisão a alinhar. (2) **Frente do Ink** — a 2.2.1 está publicada desde 04/11/2026 e já carrega equipe: a tela de usuários com perfis e a mensageria de WhatsApp/Telegram entraram na **2.2.0** (`CHANGELOG.md:56` da oficina, mesma data), assim como o aviso de backup velho na tela de restauração. A fileira em movimento tem número e data públicos: **2.3.0**, prevista para **29/01/2027** na página do produto (`docs/download.html:172`), e **Ink Equipe** é o **plano de assinatura** que chega com ela, cobrado por estabelecimento (`docs/download.html:54` e `:206`; `docs/index.html:273` mostra a coluna com a etiqueta «Pré-lançamento»). Saiu do texto a frase «nada virou cronograma público, nem número novo, nem data» — era falsa contra a vitrine pública do próprio Ink. Continua dentro da oficina, sem virar anúncio: a sequência das frentes depois da 2.3.0, IDs de migração e de risco, placar de portão e o que o cartão descreve como escopo (**0** ocorrências de `V27`–`V33`, `RK-`, `R$` e de contagem de verificações no artigo). No Gaspar, a janela flutuante como utilitário de tela — 220 px de lado, opacidade padrão 82 % regulável de 50 a 100, esmaece para 12 % perto do cursor, deixa o mouse atravessar, cede lugar em tela cheia a cada 1,5 s. Zero `<code>` na prosa (**45** `<strong>` no ficheiro, **41** no corpo entre o `<h1>` e «Contato e Links»), sem preço, sem antecipar o cartão. Rótulo **`~12 minutos`** pela régua da casa, remedido nesta passada: **2.323** palavras ÷ 200 = 11,62 (medido no `<h1>` → «Contato e Links», tags virando espaço e `split()` — o mesmo instrumento que dá 10,15 no 151, 6,24 no 150 e 7,39 no 149; o rótulo anterior, `~10 minutos`, envelheceu com o acréscimo da seção do Ink). Estreiam no acervo: a palavra «plaina» e o verbo «esmaecer» na forma «esmaece» — **0** ocorrências nos outros 151 arquivos (medido em `docs/articles/*.html`).
- **Estado honesto:** medido em **15/12/2026** nesta passada. **Ink** — `caracore-ink` ponta local `d3724b8` (15/12 09:34, **5** commits de outra mão na frente do remoto `9b92714f` de 09/12 16:13Z, **0** sujos), **12** etiquetas e **0** apontando para o HEAD, **75** commits desde a `v2.2.1` (etiqueta de 04/11/2026); o que se baixa é `v2.2.1` — release **não-rascunho** da loja `caracore-ink-releases` (ponta `aa5489a` == remoto, **15** etiquetas) publicada 04/11/2026 21:07Z com **9** ativos: `AgendaInk-2.2.1-windows-setup.exe`, `AgendaInk-2.2.1-windows.zip`, `agenda-ink-2.2.1-linux.deb`, quatro arquivos de conferência e dois manifestos. A equipe é fato de pacote publicado, não de bancada: `CHANGELOG.md:56` (2.2.0, 04/11/2026) grafa «Usuários da equipe com perfis (migração `V26`, tabela `app_users`)», a aba Config → Usuários e perfis só para administrador, os perfis **Agenda** e **Financeiro**, a jornada de 4 passos de WhatsApp/Telegram na aba Usuário e o aviso da tela de restauração sobre dossiê antigo. A frente de vocabulário por ofício está em `agenda-java/src/main/java/br/com/caracore/ink/agenda/view/ui/NicheTerminology.java:50-51` (`TATTOO` → «sessão», `DENTAL` → «consulta»); a de levar o histórico para outra máquina é o commit `252fa8a` (`P1.13 restaura em maquina nova`). O que é anúncio público do produto, e por isso entra no texto: `docs/download.html:172` («A próxima atualização do Desktop (2.3.0) está prevista para 29/01/2027; até lá o download é o v2.2.1») e `:206` (Ink Equipe, assinatura mensal por estabelecimento). O recorte técnico dessa release — faixa de schema `V27`–`V33`, `RK-29`/`RK-30`/`RK-31`, portão `774/859` — ficou na oficina. **Gaspar** (o computador) — `caracore-mascote` ponta `1424dd8` (14/12 17:52, igual ao remoto, **0** sujos), **13** etiquetas e **0** apontando para o HEAD; desktop publicado `gaspar-v1.7.4` (13/11/2026, não-rascunho) com `GasparSetup-1.7.4.exe`, `gaspar_1.7.4_amd64.deb`, `Gaspar-1.7.4-amd64.AppImage`, `latest.json` e `SHA256SUMS.txt`; `gaspar/__init__.py:9` traz `__version__ = "2.0.0"` sem etiqueta — bancada, não pacote. A alegação «projeto de uma linguagem só» foi medida: **0** arquivos `.java`/`.ts`/`.tsx`/`package.json` rastreados e **73** `.py`. **Gasparzinho** (o celular) — o aplicativo mora em `caracore-gasparzinho` e os pacotes na loja do irmão: `android-v2.0` está `draft: false` / `prerelease: false` desde **13/12/2026 18:47:09Z** com 4 ativos (`.apk`, `.aab`, `CERT-FINGERPRINT-gaspar.txt`, `SHA256SUMS.txt`). Resíduo declarado e não corrigido: `caracore-gasparzinho/docs/arquivo-de-versoes-android.md:15` ainda lista o 2.0 como «rascunho, não publicada». Constantes da janela, todas lidas no fonte: `gaspar/overlay.py:20` `SIDE = 220`, `:24` `CURSOR_ALPHA = 0.12`, `:25` `FULLSCREEN_POLL_MS = 1500`, `:34` `opacity: float = 0.82`, `:~541` `WS_EX_TRANSPARENT | WS_EX_NOACTIVATE` no Windows, `:570` `_init_x11_shape` no Linux, `:159`/`:183` `_work_area`/`_corner_positions` (SPI_GETWORKAREA, logo a barra de tarefas); o intervalo 50–100 é o do controle (`gaspar/app.py:633-634` `from_=50, to=100`) e a mesma faixa está no persisted clamp (`gaspar/config.py:103`).
- **Capa:** `2027_10_07_article_152_01.png` (1792×1024, 3.089.475 B, sha256 `93f2eebcce3696ae…deaa4fc31`) + responsivos `_01_720.webp` (719×411, 43.334 B) e `_01_1600.webp` (1599×914, 162.906 B) + prompt `assets/prompts/2027_10_07_article_152.txt`. Cena: oficina com a prateleira do «pronto» à esquerda (caixa selada, cartão em branco) e a bancada do «em obra» à direita (organizador de quatro compartimentos a cadeado, plaina, serrote, rolo de cabo), grade vazia no tubo, fantasminha translúcido no canto superior direito e cursor no inferior direito. O `alt` foi corrigido depois de ver o PNG renderizado: a seta do cursor está no canto **inferior** direito da tela, não ao lado do fantasma, e há teclado à frente do monitor — três ocorrências do texto descritivo (og:image:alt, `<img>`, prompt) ajustadas no lugar.
- **LinkedIn (outubro/2027):** artefato `docs/linkedin/2027_10_07_linkedin_etiqueta_plaina.html` + a linha de agenda em `docs/linkedin/linkedin.html` (bloco «Outubro 2027 — Artigo 152 · A etiqueta e a plaina (Ink Agenda, 2.3.0 e Gaspar)», com a nota `sala-quiet` refeita para as quatro fileiras de estado). Corpo do post medido no instrumento da casa: **2.878** caracteres com CRLF duplo entre os 8 parágrafos (**2.864** com LF); com as cinco hashtags coladas no fim, **2.969** contra o teto de 3.000 — sobram **31** (**46** com LF). Histórico no mesmo instrumento: 3.718 na primeira versão, 2.888 depois do enxugamento, 2.882 na passada do «Ink Agenda equipe + Gasparzinho», **2.878** nesta — os fatos novos (2.2.0 como pacote da equipe, 2.3.0 com data pública, Ink Equipe como plano, Gaspar × Gasparzinho nos papéis reais) foram pagos com corte nos parágrafos 2, 3, 4, 5, 6 e 7. Os blocos «Tom», «Estado honesto», «Divergência conhecida», «Onde entra a linha dos **três** produtos» e «Gate antes de publicar» foram reescritos com as mesmas fontes; saiu a nota de colisão de nome, que era efeito do erro de nomenclatura e não do acervo.
- **Ponteiro de portfólio:** o artigo olha para dentro de duas gavetas da casa que o artigo 151 arrumou; continua valendo o que a matriz publica — Ink 2.2.1 e Gaspar 1.7.4 no ar, o CSO com Freeze M1 em 28/11/2026 e nada deste texto move etiqueta, `latest.json` ou cartão de preço.

## Artigos Recentes — Setembro/2027

### Artigo 151 (30/09/2027) — A casa tem três mascotes
- **Ficheiro:** `2027_09_30_article_151.html`
- **Tema:** Gaspar (`caracore-mascote`), Gasparzinho (`caracore-gasparzinho`) e CaraCore Eco (`caracore-eco`) moram na mesma casa em gavetas separadas — cada um com seu pacote, seu canal local e sua prova própria. Em 03/12/2026 o texto foi enxugado: as contagens de arquivos por repositório, a tabela `LF` × `CRLF` e a comparação de hash saíram, e os chips de `<code>` no meio da prosa viraram descrição corrida (**0** ocorrências de `<code>`, de 47 para **24** `<strong>`). Os três temas ficaram narrativos: um assunto por gaveta, um fim de linha por arquivo (com a regra de convivência — ninguém reescreve o repositório inteiro para arrumar duas linhas) e quem responde por cada porta. As portas seguem no texto (`8766`, `8767`, TCP `49998`, UDP `49999`), agora com o fato medido da cessão: quando o motor novo já roda, a ponte antiga cede a porta e avisa no painel — `caracore-mascote` `gaspar/messaging/convivencia.py:72`, provado em `tests/test_app.py:1046`. A rota de confirmação é descrita corrida («devolve "recebido" quando entende o recado», «"não entendi" quando o corpo vem errado»), nunca pelo endereço, e o artigo não responde «essa porta não existe». O contraste com a bancada de 8 bits (Z80/TK90X, HP48SX) continua, sem mnemônico. Rótulo `~10 minutos` pela régua da casa, verdadeira: **2.031** palavras ÷ 200 = 10,15 (medido no `<h1>` → «Contato e Links», tags virando espaço e `split()` — o mesmo instrumento que dá 6,24 no artigo 150 e 7,39 no 149). A expressão «Gasparzinho» e o vocabulário Z80/TK90X/HP48SX estreiam no acervo: **0** ocorrências antes deste artigo (medido em `docs/articles/*.html`; os hits de «MSX» são `MSXML2` em código).
- **Estado honesto:** descrito como método e engenharia, não como lançamento conjunto. Medido em 03/12/2026: `caracore-mascote` na ponta `b0a8f19` — igual ao remoto, com `61a3320` logo abaixo por um commit só de CI (PR #30, Node 24 no `gaspar.yml`) — com **13** etiquetas e **0** caminhos sujos (a loja serve `gaspar-v1.7.4` e `android-v1.7`); `caracore-gasparzinho` em `4990161`, **0** etiquetas próprias e **0** sujas, **1** commit na frente do remoto `aca3ff8` — o pacote dele sobe na loja do irmão; `caracore-eco` em `8ae1c91` com **2** etiquetas (`v1.0.0` e `v1.0.1`, a 1.0.1 de 30/11/2026 com 226.192 B), **0** sujas e **3** commits na frente do remoto `403c069`. O canal `https://api.caracore.com.br/releases/eco/latest.json` continua **404** (`no_release`), re-medido nesta passada, então o artigo não promete atualização automática pelo ar. Os três HEADs são de outra mão e nada deles foi tocado aqui. `AGUARDANDO DISPOSITIVO` é apresentado como estado legítimo de espera, nunca como falha, com a regra de bancada de nunca endereçar `emulator-5556`.
- **Capa:** `2027_09_30_article_151_01.png` (1792×1024) + responsivos `_01_720.webp` (719×411) e `_01_1600.webp` (1599×914) + prompt `assets/prompts/2027_09_30_article_151.txt`
- **Ponteiro de portfólio:** os três produtos seguem as fichas da matriz — Gaspar como ferramenta do PDV 4, Eco com 1.0.1 publicado e canal `latest.json` ainda aberto. Nenhuma das três superfícies é pré-requisito de outra.

### Artigo 150 (22/09/2027) — Quatro cores na parede
- **Ficheiro:** `2027_09_22_article_150.html`
- **Tema:** CaraCore Eco — leitura de presença por Bluetooth dentro da loja, por objeto/mesa/comanda cadastrado (nunca por pessoa), tempo de permanência por zona e painel verde/amarelo/vermelho/cinza, com uma cor reservada para o que não foi lido. Redação em linguagem de gestor, sem jargão de engenharia, rótulo `~6 minutos` (medida pela régua da casa: `<h1>` → «Contato e Links», 200 palavras/min). Processamento todo na máquina da loja; a internet entra só na pergunta «existe versão nova?» e o Eco não envia SMS, não notifica cliente nem manda registro para fora da loja.
- **Estado honesto:** descrito como projeto e engenharia, não como lançamento. Medido no ponta `8336371` (28/11 18:01), não mais no `df6f30b`: `caracore-eco` tem **34** classes de domínio em `android/src/main/java/br/com/caracore/eco/dominio/` (eram **33** no `df6f30b`), a bancada fecha **66 verificações / zero falhas** (verde) e a camada de dados **58 verificações / 7 falhas → portão vermelho**, então nada é empacotado com esse portão aberto — lido em `caracore-eco/BUILD.md:32` e `:35` no próprio commit. A cartilha JUnit (`BUILD.md:33`) tem **dois** números, um por commit: `OK (41 tests)` em `df6f30b` e `OK (142 tests)` em 7,36 s no ponta (43 de domínio + 23 do canal + 32 da faixa + 44 do convite). Nenhum dos dois foi executado aqui: ambos lidos do `BUILD.md`. **zero etiquetas** (`git tag` = 0), **zero releases** (`gh api repos/chmulato/caracore-eco/releases` = 0) e `.../releases/eco/latest.json` em **404**, re-medidos em 28/11/2026. Sem botão de download. **Divergência registrada, sem escolha silenciosa:** o `OK (142 tests)` anunciado no commit não é reproduzido pela esteira daquele commit — o `ferramentas/rodar-testes-unitarios.bat` de `8336371` varre só `.../eco/dominio` e `android/src/test/java` (**4** `*Test.java` rastreados contra **7** no disco), e as duas raízes que fecham os 23 + 44 + 32 — `.../eco/atualizacao` e `.../eco/comum` — **não estão no commit**: o script tem **+34/−1** na árvore de trabalho e os dois pacotes são não rastreados. Não rastreados contados com o caminho completo dos pacotes: **3** arquivos novos em `.../eco/dados/` (`Executor.java`, `ProjetorBanco.java`, `RecomposerBanco.java`) e **0** em `.../eco/dominio/`, onde há **4** rastreados modificados (3 em `src/main` + 1 em `src/test`), mais **1** modificado em `.../eco/dados/` (`EsquemaBanco.java`). **Correção desta linha, emenda aberta às 18:26 e fechada às 18:29 (hora local desta máquina; o corpo acima foi medido entre 18:19 e 18:25 e commitado em `96f738b` às 18:25):** ela dizia "a cópia do `BUILD.md` ainda não enviada na árvore de trabalho do Eco" — essa cópia entrou no `8336371` e o `BUILD.md` está limpo contra o ponta (nenhuma linha dele no `git status` de 18:29); dizia "o post do LinkedIn do artigo 150 descreve essa cópia como 66 casos" — o post foi corrigido no lugar em `cc42f15` e hoje traz os dois números com o SHA de cada um; e o "4 arquivos novos não rastreados em `dados/` e `dominio/`" saiu de um pathspec que não casava caminho nenhum, porque os pacotes vivem em `android/src/main/java/br/com/caracore/eco/` — `git status -- dados dominio` no Eco devolve vazio. **O que a recontagem de 18:29 mudou:** os "**0** não rastreados em `dominio/`" de 18:25 deixaram de ser 0 — são **3** (`AlavancaDeAvaliacao.java` nascido 18:27:39, `RaioDeAcao.java` 18:27:40, `LinhaDeCobertura.java` 18:28:16) e o pacote passou a **37** `.java` no disco contra **34** no ponta; o **34** desta linha é `git ls-tree` do `8336371`, não contagem do disco. **A árvore do Eco é alvo móvel enquanto eu leio, e isso é fato medido:** dois lances 23 s apartados deram **4** e depois **5** não rastreados em `aparelho/` (o quinto, `CartaoDeCobertura.java`, nasceu às 18:28:59). Retrato das 18:29:39 — **36** não rastreados no repo (`atualizacao` 14 em main + 2 em test, `aparelho` 5, `ferramentas` 5, `dados` 3, `dominio` 3 em main, `comum` 3 em main + 1 em test) e **9** rastreados modificados (`dominio` 3 main + 1 test, `dados` 1 main, `ferramentas` 1 — o `.bat` do runner). Qualquer contagem daqui sai datada ao minuto e envelhece no próximo arquivo que o Eco escrever. **Armadilha desta emenda, registrada antes de virar alegação:** a checagem de "`BUILD.md` limpo" saiu `False` porque comparava `repr(saida) == ''`, que nunca é verdadeiro — o falso sujo não entrou no texto; e `git log --date=format` com aspas simples embutidas dentro de `shell=True` devolve a coluna de hora vazia.
- **Capa:** `2027_09_22_article_150_01.png` (1792×1024) + prompt `assets/prompts/2027_09_22_article_150.txt`
- **Ponteiro de portfólio:** CSO Gestão de Frotas (em produção desde 06/10/2026) e CSO Transporte (alvo conjunto 08/11/2028) — nenhum dos dois como pré-requisito do Eco.

## Artigos Recentes — Agosto/2027

### Artigo 146 (25/08/2027) — Entre o Balcão e a Portaria
- **Ficheiro:** `2027_08_25_article_146.html`
- **Tema:** CaraCore Hub no PUDO Clássico; PUDO Condomínio como proposta em planejamento, ainda não implementada.
- **Capa:** `2027_08_25_article_146_01.png`

### Artigo 145 (17/08/2027) — Três Ferramentas, Papéis Claros
- **Ficheiro:** `2027_08_17_article_145.html`
- **Tema:** Papéis complementares de Gaspar, Ink Agenda e CaraCore PDV, sem sugerir uma integração geral entre os produtos.
- **Capa:** `2027_08_17_article_145_01.png`

## Publicações e agenda verificadas — 14/11/2026

- Artigos 145 e 146 estão no blog público; o workflow GitHub Actions `43593863756` concluiu `validate`, `deploy` e `publish-linkedin` após o commit `b9c9609`.
- LinkedIn: artigo 145 `urn:li:share:7527343782082535424`; artigo 146 `urn:li:share:7527343790320431105`.
- URLs: `https://retro.caracore.com.br/articles/2027_08_17_article_145.html` e `https://retro.caracore.com.br/articles/2027_08_25_article_146.html` (HTTP 200 verificado).
- Artigo 108 (14/11) publicado com atraso pelo workflow `43596519937`: `urn:li:share:7527351856835133440`; ledger atualizado no commit do bot `76ff62a`.
- Agenda no workflow `.github/workflows/deploy.yml`: artigos 109–116 nas datas 30/11, 03/12, 08/12, 12/12, 18/12, 20/12, 25/12 e 30/12, sempre às 07h30 `America/Sao_Paulo`. Seletor limitado ao ano de 2026; o Actions pode iniciar após 07h30 por fila. Todas as páginas agendadas responderam HTTP 200.

## Artigos Recentes — Julho/2027

### Artigo 139 (14/07/2027) — Quando a Conta Chega: FinOps e Custos
- **Ficheiro:** `2027_07_14_article_139.html`
- **Tema:** FinOps, produtividade medida, governança de custos em cloud vs. local, responsabilidade financeira.
- **Capa:** `2027_07_14_article_139_01.png`

### Artigo 138 (10/07/2027) — A Síndrome do Front-End Pesado
- **Ficheiro:** `2027_07_10_article_138.html`
- **Tema:** HTML-First (HTMX/Quarkus) contra o inchaço de SPAs nos 5.500 municípios; sustentabilidade de software.
- **Capa:** `2027_07_10_article_138_01.png`

### Artigo 137 (05/07/2027) — O Próximo Balcão (Java, Rust e PDV)
- **Ficheiro:** `2027_07_05_article_137.html`
- **Tema:** Trilogia do PDV — uso da bagagem de automação para sustentar arquitetura local e resiliente com Java e Rust.
- **Capa:** `2027_07_05_article_137_01.png`

### Artigo 136 (28/06/2027) — Quando a Bagagem Virou Produto
- **Ficheiro:** `2027_06_28_article_136.html`
- **Tema:** História e evolução do Cara Core PDV a partir de operações reais de cadastro, caixa e emissão de notas.
- **Capa:** `2027_06_28_article_136_01.png`

### Artigo 135 (21/06/2027) — Antes do Caixa: A Bagagem que Virou Engenharia
- **Ficheiro:** `2027_06_21_article_135.html`
- **Tema:** Automação fiscal, arquivos SAP e regras de auditoria que alicerçaram a visão de produtos da Cara Core.
- **Capa:** `2027_06_21_article_135_01.png`

## Artigo recente — Sobriedade técnica / IA (134)

- **Data:** 18/06/2027
- **Ficheiro:** `2027_06_18_article_134.html`
- **Tema:** IA como motor de produtividade, arquitetura proporcional, soberania local, offline-first e Bunker Digital.
- **Capa:** `2027_06_18_article_134_01.png`

## Artigo recente — Três motores / Funding (133)

- **Data:** 14/06/2027
- **Ficheiro:** `2027_06_14_article_133.html`
- **Tema:** Análise de cota (US$ 20/mês · US$ 800 até dez/2029), PDV · CSO · Hub como motores, brincos cedem, transparência de funding.
- **Links no texto:** `planning.html` (estado L1) · `planning.html#patrocinio` (Funding) · `ecosistema.html#roadmap` · lojas PDV/CSO/Hub

## Artigo recente — Fortaleza Digital / IA (117)

- **Data:** 05/01/2027
- **Ficheiro:** `2027_01_05_article_117.html`
- **Tema:** Fortaleza digital contra o exagero do mercado de IA, sistemas locais independentes de internet, controle de dados.
- **Links no texto:** `#pdv-coexistencia`, `#controle-de-dados`, `#sistemas-locais`

## Artigo recente — Helianto Condominium (116)

- **Data:** 30/12/2026
- **Ficheiro:** `2026_12_30_article_116.html`
- **Tema:** Helianto Condominium: Java 25, Spring Boot 4, multi-tenancy real, BolePix e soberania de dados.

## Artigo recente — Engenharia B2B / IA (115)

- **Data:** 25/12/2026
- **Ficheiro:** `2026_12_25_article_115.html`
- **Tema:** Portal PJ, contratação na era da IA, consultoria boutique, tom pragmático (FinOps/híbrido)
- **Links no texto:** CNN reportagem, `#engenharia-b2b`, `#decisoes-engenharia`, `suporte-local.html`

## Artigo recente — PDV Rust (114)

- **Data:** 20/12/2026
- **Ficheiro:** `2026_12_20_article_114.html`
- **Tema:** Segunda linha PDV Rust + Tauri 2; coexistência com Java; **não** migração forçada
- **Links no texto:** GitHub Releases, pdv-rust, pdv, portfólio `#pdv-coexistencia`

## Artigos de Destaque — Temporada I (92–95)

- **Artigo 95 (25/07/2026):** *Quando o Login Vira Infraestrutura* (`2026_07_25_article_95.html`). Bastidores de autenticação, OIDC, OAuth 2.1, PKCE e o pacote Python `area51-config` de Área 51.
- **Artigo 94 (18/07/2026):** *Quando a Escola Ganha uma Pista* (`2026_07_18_article_94.html`). Circuito Ferradura, oficina prática escolar de 40 horas e 6 fases, usando o ábaco romano como máquina de estado física antes de programar em Python.
- **Artigo 93 (11/07/2026):** *A Picareta Digital no Chão do Lab* (`2026_07_11_article_93.html`). O simulador local desktop do Minerador 4.0, ensinando purificação de Neodímio a partir de Monazita e calculando pontuações de sustentabilidade via Python.
- **Artigo 92 (04/07/2026):** *Ouro, Prata e Silício* (`2026_07_04_article_92.html`). Lançamento do Minerador 4.0 em Campo Largo (Parque Newton Puppi). As três metáforas da matéria e o lastro físico na tecnologia.

## Integração LinkedIn — publicação automática (registrado em 10/11/2026)

- **App LinkedIn:** «Artigos Retrô» · escopo `w_member_social` (60 dias de validade) + `openid`, `profile`, `email`
- **Secrets do repo:** `LINKEDIN_ACCESS_TOKEN` + `LINKEDIN_AUTHOR_URN` = `urn:li:person:T1Qv_OE1K3` (o `sub` é pairwise por app — nunca reutilizar URN de outro app)
- **Token atual:** gerado em **10/11/2026**, expira **~09/01/2027** → renovar até **05/01/2027** (gerador: https://www.linkedin.com/developers/tools/oauth/token-generator, marcar os três escopos; lembrete `.ics` em Downloads)
- **Fluxo:** `deploy.yml` (validate → deploy → publish-linkedin; um único job de publicação desde 24/11/2026). Script `tools/publish_linkedin.py`; modos: diff do push (padrão), `--latest`, `--article N` — os dois últimos via `workflow_dispatch` com input `article` (disparos sequenciais: o grupo de concorrência `pages` cancela simultâneos)
- **Canal da empresa — cortado em 24/11/2026 (histórico):** o job `publish-linkedin-company` existiu de 16/11 a 24/11 e postava os mesmos artigos em `urn:li:organization:16249601`, com ledger próprio `linkedin_company_published.json`. Ele dependia dos secrets `LINKEDIN_ORG_ACCESS_TOKEN` (escopo `w_organization_social`, que exige aprovação da Community Management API) e `LINKEDIN_ORG_URN`, **que nunca existiram** em nenhum dos quatro ambientes: o job fechava verde em dry-run sem publicar nada, e as datas de dezembro fingiriam sucesso na página. Saiu do `deploy.yml` a pedido do dono. O ledger fica sem escritor e é histórico; as 7 chaves vieram de publicação manual no painel: #143, #108, #146, #145, #147, depois #148 (o painel já o mostrava no ar desde ≈20/11, sem constar no ledger) e #149 (publicado pelo dono no painel) no commit `5aee24d` com `[skip linkedin]`; #144 ainda não foi. O ledger guarda as entradas que não filtram por data (`--latest`, `--article N`, diff do push); o `--due-today` só seleciona dentro da janela 15/11/2026–31/12/2026 (`tools/publish_linkedin.py:179-186`, `SCHEDULE_START`/`SCHEDULE_END`), então artigo de 2027 nunca entra pelo agendamento
- **Regras da API:** header `LinkedIn-Version: 202601` é obrigatório; thumbnail da capa sobe pela Images API (`initializeUpload` → PUT) a partir do `og:image` — LinkedIn não faz scraping; **nunca** colocar URL solta no commentary (o markdown corrompe `_`); tokens só existem como secret — nunca em chat/argv/arquivo
- **Privacidade:** página `docs/privacidade.html` (URL a manter cadastrada nas Settings do app LinkedIn)
- **Status:** posts 143 e 144 publicados com thumbnail em 10/11/2026 (`urn:li:share:7526091630282596352`, `urn:li:share:7526092112099082241`) e **imagem confirmada no card** pela atividade do perfil no mesmo dia; validação ponta a ponta OK — dry-run verde, 904 checks do `validate_site.py`

## Convenções

- Discurso PDV: dois desktops, mesma promessa Bunker; evitar “PDV v3” sozinho e “substitui Java”
- Versões: v3.2.4-free Java (loja) · v4.0.0-rc2 Java (prévia estacionada) · v0.1.2 Rust
