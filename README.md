# Artigos Retrô — Cara Core Informática

Portal e acervo de artigos publicados no LinkedIn pela Cara Core Informática. Uma coleção de 152 artigos organizados por data, com foco em inovação, engenharia de software, arquitetura, negócios, estratégia e produtos do ecossistema Cara Core.

## 🤖 Como este repositório se explica para qualquer agente

O portal é mantido por ferramentas de IA diferentes, então a instrução **não mora em pasta de IDE**. Vive em três arquivos abertos, na raiz, em Markdown puro:

| Arquivo | Papel | Quem lê |
|---|---|---|
| **[`AGENTS.md`](AGENTS.md)** | manual de operação: mapa do repositório, estrutura de artigo, voz e prosa, ciclo de publicação, portões, esteira, roteiro de homologação | qualquer agente ou ser humano |
| **[`GUARDRAILS.md`](GUARDRAILS.md)** | a cerca: o que nunca se faz, mesmo com tudo verde | qualquer agente ou ser humano |
| **[`MEMORIA.md`](MEMORIA.md)** | registro datado do que já foi medido e publicado — histórico, não instrução | quem precisa do contexto anterior |

Não há regra em `.cursor/`, `.qoder/`, `.cline/`, `.windsurf/`, `.roo/` ou `.agents/`. Sobraram apenas dois ponteiros de descoberta automática do GitHub — [`.github/copilot-instructions.md`](.github/copilot-instructions.md) e [`.github/agents/qa-homologacao.agent.md`](.github/agents/qa-homologacao.agent.md) — cada um com três linhas mandando ler o `AGENTS.md`. Nenhum conteúdo vive ali. Mudar uma regra é mudar o `AGENTS.md`; uma entrada só vale para todas as ferramentas.

## 📋 Estrutura

- **Raiz** — arquivos de trabalho e registro, que **não** são página e não aparecem no site
  - `AGENTS.md` (manual de operação) · `GUARDRAILS.md` (cerca) · `MEMORIA.md` (registro datado)
  - `README.md` · `ARQUIVO_FACEBOOK.md` · ledgers JSON da publicação
  - `tools/` (geradores e validadores) · `test_blog.py` e `test_publish_linkedin_schedule.py`
- **`docs/`** — Pasta publicada pelo GitHub Pages
  - **`index.html`** — Página principal com listagem completa e filtros de busca
  - **`feed.xml`** — Feed RSS para inscrição e distribuição

  - **`docs/articles/`** — Diretório contendo todos os 152 artigos HTML
  - Convenção de nomenclatura: `YYYY_MM_DD_article_(NN).html` (ex.: `2026_05_23_article_86.html`)
  - Data no nome = data de publicação no calendário estratégico
  - O nome das imagens acompanha o nome do artigo: `YYYY_MM_DD_article_NN_01.png`, `YYYY_MM_DD_article_NN_02.png` etc.

  - **`docs/articles/assets/`** — Recursos compartilhados
    - `css/` — Estilos dos artigos
    - `img/` — Imagens e gráficos dos artigos; PNGs originais são fallback e têm variantes WebP responsivas de até 720 e 1600 px
    - `js/` — Scripts de funcionalidade
    - `prompts/` — Prompts usados para geração de imagens dos artigos

## 🔍 Como Visualizar

1. **Localmente**: Abra `docs/index.html` em um navegador
2. **Online**: Visite https://retro.caracore.com.br/

## 🏷️ Filtros e Tags

Os artigos são indexados por temas como:
- **Cloud & Infrastructure**: AWS, CDK, EC2, RDS, PostgreSQL
- **Development**: Python, Java EE, Flutter, Design Patterns
- **Data & Analytics**: Dashboard, Performance, Cache, Redis
- **Business**: SaaS, E-commerce, Compliance, Auditoria
- **Security & Privacy**: Segurança, LGPD, Criptografia, OIDC
- **Produtos Cara Core**: Área 51, Reino OIDC, Circuito Ferradura, Minerador 4.0, ETE, PDV, Hub, Helianto Condominium
- E muitos outros (50+ tags)

Use a barra de busca em `docs/index.html` para filtrar por tema, tecnologia, produto ou palavra-chave.

## 📊 Conteúdo

**Total**: 152 artigos (01 a 152)
- **Período**: Fevereiro 2024 — Outubro 2027
- **Calendário público**: artigos futuros permanecem visíveis no índice e no RSS, conforme o planejamento editorial
- **Cobertura**: Publicações regulares semanais
- **Divisão temporal**: 32 artigos em 2024, 33 em 2025, 51 em 2026, 36 em 2027

## 🧭 Ciclo Editorial 2026-2027

O segundo semestre de 2026 e o primeiro semestre de 2027 incluem frentes editoriais de produtos, com artigos alinhados às oficinas e vitrines do ecossistema:

- **Área 51** — Identidade federada, OIDC/OAuth 2.1, PKCE, auditoria, LGPD e acesso governado
- **Reino OIDC** — Formação conceitual sobre identidade, tokens, fluxos e federação
- **Circuito Ferradura** — Oficina de lógica, Python, ábaco romano, segurança digital e formação técnica
- **Minerador 4.0 / ETE** — Campo, Lab, Mercado, hidrometalurgia, terras raras e simulação em Python
- **Helianto Condominium** — SaaS de administração condominial com soberania de dados, motor financeiro e BolePix
- **A Divina Peleja do Caixa Soberano** — Série técnica em 9 cantos sobre a arquitetura do CaraCore PDV (borda física offline-first resiliente baseada em Java 25, SQLite WAL, HTML-First/HTMX e Outbox Pattern)
- **Trilogia do PDV** — Três artigos de 2027 conectando a bagagem profissional de automação fiscal, a maturação em produto e o planejamento de continuidade em Java e Rust para uma operação local resiliente
- **Sobriedade Técnica e Pragmatismo** — Reflexões de meio de 2027 sobre a era da IA, transparência de funding B2B (os três motores da Cara Core) e a superação da síndrome do front-end pesado em favor de arquiteturas HTML-First para os 5.500 municípios
- **Agentes e modernização** — A experiência com IA na evolução de produtos desktop, Gestão de Frotas e o futuro Gestão de Transporte com processamento local de dados sensíveis

Os artigos foram revisados para manter leitura objetiva, com foco em aplicação prática, clareza técnica e baixa repetição entre textos.

## 📣 Divulgação nas redes

### Facebook — feito à mão, dentro da Meta (desde 24/11/2026)

- **Não há mais automação do Facebook neste repositório.** As chamadas dos artigos são agendadas nas ferramentas da própria Meta — Business Suite / Planejador da Página Cara Core Informática. A agenda editorial não mudou: os artigos seguem saindo terças e quintas, às 09h de Brasília, e a chamada acompanha a mesma data.
- A máquina que existia (workflows, módulos de envio, 17 arquivos de fila e os ambientes `facebook` e `facebook-auto` com a chave de acesso) foi removida em 24/11/2026. As regras antigas, a lista do que foi cortado e a medição da última semana estão em [`ARQUIVO_FACEBOOK.md`](ARQUIVO_FACEBOOK.md) — isso é registro, não instrução.
- **As sete campanhas que a Meta já tinha confirmado antes do corte vão ser publicadas** nas datas próprias: 26/11, 01/12, 03/12, 08/12, 10/12, 15/12 e a que estava reservada como `a148`. Elas já estavam agendadas lá dentro, e o corte tirou daqui só a máquina que as enviou. Nada foi cancelado, e nada precisava ser.
- **Quem lança a publicação no histórico passa a ser você**, à mão: quando o post aparecer na Página, anote em `facebook_publication_history.json` o link e a data reais. A esteira não faz mais isso por ninguém.
- **Ficaram como registro histórico:** `facebook_publication_history.json` (publicações conferidas) e as 21 páginas `docs/facebook/*.html` (recontado em 15/12/2026; o texto dizia 23). Não movem nenhuma automação e não devem ser apagados — fazem parte do acervo do site.
- A tabela completa de datas, as evidências e os cuidados para retomar aquela campanha estão em [`caracore-site/docs/ECOSYSTEM_MEMORIA.md`](../caracore-site/docs/ECOSYSTEM_MEMORIA.md), na seção “Campanha Facebook do Retrô” — texto anterior ao corte.

### LinkedIn — automação em funcionamento

- `.github/workflows/deploy.yml` publica no perfil pessoal depois do deploy: em cada push, no disparo manual e nas datas agendadas. O horário dos disparos automáticos é **07h30 de Brasília** (`America/Sao_Paulo`).
- **Agenda até 31/12/2026:** #109 (30/11), #110 (03/12), #111 (08/12), #112 (12/12), #113 (18/12), #114 (20/12), #115 (25/12) e #116 (30/12).
- **O canal da empresa saiu da esteira em 24/11/2026:** as credenciais dele nunca existiram, então o job fechava verde sem publicar nada e as datas de dezembro fingiriam sucesso na página Cara Core Informática. O arquivo `linkedin_company_published.json` permanece como registro histórico.
- **Para publicar somente documentação ou ajustes do blog, sem postar no LinkedIn**, inclua `[skip linkedin]` na mensagem do último commit do push. A validação e o site continuam sendo publicados; o canal do LinkedIn é ignorado somente nesse push.

## 🔗 Integração com Cara Core

Este repositório é parte do ecossistema Cara Core:
- **Cara Core Hub** — Plataforma central de orquestração
- **Cara Core PDV** — Sistema de ponto de venda
- **Reino OIDC** — Trilha didática de identidade e autenticação
- **Área 51** — Implementação e suporte para identidade federada empresarial
- **Circuito Ferradura** — Formação prática em lógica, Python e segurança digital
- **Minerador 4.0 / ETE** — Engenharia de terras raras, hidrometalurgia e simulação
- **Helianto Condominium** — SaaS condominial com soberania de dados e liquidação via BolePix

Veja o portfólio completo em https://www.caracore.com.br.

## 📝 Metadados

Cada artigo contém:
- **Título e descrição** — Contexto e resumo
- **Metadados Open Graph** — Para compartilhamento social
- **Tags e categorias** — Para filtros e busca
- **Link canônico** — URL oficial do artigo
- **Imagens de capa** — Para redes sociais
- **Prompts de imagem** — Mantidos em `docs/articles/assets/prompts/` e junto com imagens de 2027

## ✅ Validação

Os quatro portões obrigatórios, com a saída esperada de cada um, estão na seção 9 do [`AGENTS.md`](AGENTS.md). Em resumo:

- Executar `python tools/validate_site.py` para conferir cards, resumos, capas, categorias, ordem/datas do RSS, breakpoints declarados, recursos servidos por HTTP local, landmarks dos artigos e a suíte de integridade
- Executar `python tools/validate_social_metadata.py` para conferir o contrato de metadados, o canonical e o JSON-LD de todas as URLs
- Executar `python test_blog.py` para a suíte offline-first: caminhos relativos, semântica e ausência de carga externa
- Executar `git diff --check` no lote, além da higiene de arquivo (UTF-8 sem BOM, zero CR, zero caractere de reposição)
- Executar `python tools/generate_responsive_images.py` ao adicionar ou atualizar imagens de artigos; gera variantes WebP para imagens 01, 02, 03 etc. e atualiza os elementos `<picture>`
- Para sincronizar ou regenerar o feed RSS padronizado com metadados visuais, categorias e enclosures: `python tools/generate_feed.py`
- Para testar um preview já iniciado ou uma URL publicada, executar `python tools/validate_site.py --url http://127.0.0.1:8766/` (ou `https://retro.caracore.com.br/`)
- Conferir se `docs/index.html` e `docs/feed.xml` apontam para os artigos corretos
- Conferir se `og:image`, `twitter:image` e `<img>` usam a mesma capa local `YYYY_MM_DD_article_NN_01.png`
- Manter prompts em `docs/articles/assets/prompts/` ou pastas associadas — e saber que o `*.txt` do `.gitignore` deixa esses registros fora do Git
- Validar XML do `feed.xml`

O validador não substitui homologação visual e funcional em navegador: confirme também a renderização responsiva, a operação dos filtros e a acessibilidade por teclado. O roteiro dessa checagem, área por área, é a seção 12 do [`AGENTS.md`](AGENTS.md).

## 📖 Licença

Conteúdo © Cara Core Informática. Consulte o arquivo `LICENSE` para mais informações.

---

**Última atualização**: Outubro 2027
**Manutenção**: [GitHub Repository](https://github.com/chmulato/caracore-retro)
