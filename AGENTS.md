# AGENTS.md — manual de operação do portal Cara Core Retrô

**Leitura obrigatória para qualquer agente** (Cursor, Qoder, Cline, Windsurf, Copilot, Codex, Gemini CLI, script próprio ou ser humano).
Este arquivo é a **única fonte de instruções** deste repositório. Ele é deliberadamente independente de ferramenta: nenhuma regra
vive em pasta oculta, formato proprietário ou memória de IDE.

- Cercas inegociáveis (o que **nunca** fazer): [`GUARDRAILS.md`](GUARDRAILS.md)
- Registro datado e histórico de estado (o que **já foi medido**): [`MEMORIA.md`](MEMORIA.md)
- Visão humana do acervo: [`README.md`](README.md)

---

## 1. O que é este repositório

| Item | Valor |
|---|---|
| Repositório | `caracore-retro` (**público**) |
| Superfície | portal **Retrô** — `https://retro.caracore.com.br/` |
| O que é | acervo editorial estático (revista digital) dos artigos da Cara Core Informática |
| O que **não** é | loja, oficina de produto, matriz institucional (`caracore.com.br`), Sala de Operações (`tools.caracore.com.br/sala/`) |
| Publicação | GitHub Pages servindo a pasta **`docs/`** via `.github/workflows/deploy.yml` |
| Fluxo | editar a própria cerca → rodar os portões (§9) → commit com caminhos explícitos → push (só com autorização) |

**`docs/` é o site.** Tudo que estiver dentro de `docs/` é publicado e indexado, salvo marcação explícita de `noindex`.
Arquivos de trabalho e registro ficam na **raiz** do repositório e nunca são linkados pelo site.

## 2. Mapa do repositório

| Caminho | Papel |
|---|---|
| `docs/index.html` | índice/revista — hero do artigo mais recente + cards com `data-tags`, `data-summary` e data legível |
| `docs/articles/YYYY_MM_DD_article_NN.html` | um artigo por arquivo (data do calendário editorial no nome) |
| `docs/articles/assets/img/` | capa `YYYY_MM_DD_article_NN_01.png` + variantes `_01_720.webp` e `_01_1600.webp` |
| `docs/articles/assets/prompts/` | registro do prompt de cada capa (**`.txt` é ignorado pelo Git** — ver §12) |
| `docs/articles/others/` | material de bastidor do acervo, com `noindex` |
| `docs/feed.xml` | RSS 2.0 gerado (enclosures com bytes reais, Media RSS, categorias) |
| `docs/sitemap.xml` | URLs indexáveis — **sem** `<lastmod>` neste portal |
| `docs/privacidade.html` | política usada pelo app LinkedIn; URL cadastrada nas Settings do app |
| `docs/facebook/`, `docs/instagram/`, `docs/linkedin/`, `docs/regis/` | artefatos de campanha (Sala) — `noindex, nofollow`, canonical apontando para `tools.caracore.com.br/sala/…` |
| `tools/` | geradores e validadores (comandos em §9) |
| `test_blog.py`, `test_publish_linkedin_schedule.py` | suítes da raiz |
| `linkedin_published.json` | ledger da publicação LinkedIn |
| `facebook_publication_history.json` | registro manual das publicações Facebook |
| `ARQUIVO_FACEBOOK.md` | regras e medições antigas da automação cortada — **não executar nada dali** |

## 3. Modelo agêntico aberto (política anti-lock-in)

1. **Uma entrada só.** Instrução de agente vive em `AGENTS.md` na raiz. Não criar nem manter regra em `.cursor/`, `.qoder/`,
   `.cline/`, `.windsurf/`, `.aider/`, `.roo/` ou equivalentes.
2. **Ponteiro é exceção, não casa.** Quando uma ferramenta **só** descobre instrução por caminho fixo (ex.: GitHub Copilot com
   `.github/copilot-instructions.md`), o arquivo tem no máximo **3 linhas de texto** — cabeçalho e o frontmatter exigido pelo formato
   não contam — e manda ler este `AGENTS.md`. Substância nunca se duplica lá.
3. **Nada de caminho absoluto de estação.** Referências são sempre `repositório → caminho/relativo`. Um `D:\…` escrito num doc
   é defeito: prende a instrução a uma máquina.
4. **Formato aberto.** Markdown puro, UTF-8 sem BOM, LF. Sem frontmatter de IDE (`alwaysApply`, `globs`) e sem binário proprietário
   para guardar memória.
5. **Memória se escreve, não se confabula.** Fato novo com data entra em `MEMORIA.md` como registro datado; regra nova entra **aqui**.
   Alegação que envelheceu se corrige no lugar, datada — não se apaga o registro anterior.

## 4. Estrutura de um artigo

```
docs/articles/2027_10_07_article_152.html
docs/articles/assets/img/2027_10_07_article_152_01.png        (16:9, 1792×1024)
docs/articles/assets/img/2027_10_07_article_152_01_720.webp   (≈719×411)
docs/articles/assets/img/2027_10_07_article_152_01_1600.webp  (≈1599×914)
docs/articles/assets/prompts/2027_10_07_article_152.txt       (prompt e razão da cena)
```

- **`<main class="container">`** envelopa o conteúdo; **um único `<h1>`**; `<h2>`/`<h3>` dentro do artigo.
- **Capa:** `<picture class="article-hero">` com `<source type="image/webp" media="(max-width: 680px)" srcset="…_720.webp">`,
  depois `<source type="image/webp" srcset="…_1600.webp">` e `<img src="…_01.png">` de reserva — **nesta ordem**, sem `<img>` com
  `float:right`.
- **`alt`** descreve a cena de verdade (olhar o PNG renderizado antes de escrever), não o tema abstrato.
- **Cordel** de abertura, **`quote-box`** com princípio, **lousa (`chalkboard`)** em duas colunas (técnica × negócio) e
  **`<div class="note">`** onde cabe medida de leitura.
- **Tempo de leitura (régua da casa):** palavras do `<h1>` até «Contato e Links», tags virando espaço, `split()`, ÷ **200 wpm**,
  arredondado para cima no rótulo `~N minutos`. Ex.: 2.323 palavras ÷ 200 = 11,62 → `~12 minutos`. O rótulo é consequência da
  medição, nunca um valor herdado do artigo anterior.

## 5. Voz e conteúdo (o que torna o texto "da casa")

- **Estado antes do adjetivo:** `publicado` / `recém-saído` / `em lançamento com data pública` / `em obra sem pacote` / `no plano`.
- Data futura só como **«prevista para»**, nunca «já sai» — e só quando a data **já está publicada** na superfície do produto.
- Sem hype, sem ironia ácida, sem crítica social (esse registro é do blog pessoal, não desta vitrine).
- Negrito é `<strong>`, **jamais** `**markdown**` dentro do HTML (renderiza literal).
- **Zero chips de `<code>` na prosa**: constante, endereço de função e nome de arquivo viram descrição corrida.
- **Sem placar**: contagem de testes, verificações, commits ou cobertura não entra em texto publicado.
  Precedente: duas bancadas diferentes publicaram o mesmo número e o leitor leu como um só.
- Fato de produto se cita **com a fonte medida** (`arquivo:linha`, release, SHA) — e nunca se inventa número.

## 6. Discrição entre repositórios (público × privado)

- As oficinas de produto (`caracore-ink`, `caracore-pdv`, `caracore-cso-quarkus`…) podem ser **privadas**: o que circula nelas
  (IDs de migração tipo `V27`–`V33`, registros de risco `RK-…`, nomes de onda, placares de portão, hostnames internos, chaves)
  **não vira artigo nem post**. O padrão de varredura de um lote: **0** ocorrências de `V\d\d`, `RK-`, `R$` e host interno no texto publicado.
- O que **é** público porque está escrito na vitrine do produto (versão, data prevista, plano, preço anunciado) pode ser citado,
  com o verbo da fonte («prevista para…») e a página de onde foi lido.
- Correção de artefato publicado = versão nova; nunca se troca o ativo de uma release existente.
- Repositórios vizinhos são **cerca alheia**: não se edita, não se reverte, não se comita o trabalho de outra mão (§3 e §4 do `GUARDRAILS.md`).

## 7. Categorias visuais da revista

`PDV` · `Identidade Digital` · `Roadmap` · `Circuito` · `Mineração e ETE` · *(fallback)* `Tecnologia`.
As categorias aparecem no card do índice, no `<meta>`/JSON-LD e nas `<category>` do RSS — mudá-las é mexer em índice, feed e validador juntos.

## 8. Ciclo de publicação de um artigo novo

1. Escrever `docs/articles/YYYY_MM_DD_article_NN.html` seguindo §4 e §5.
2. Gerar a capa 16:9 (`…_01.png`), gravar o prompt em `assets/prompts/` e criar as variantes WebP:
   `python tools/generate_responsive_images.py`.
3. Montar os metadados sociais: editar `<title>` e `<meta name="description">` **à mão** e então rodar
   `python tools/social_metadata.py` (home + artigos + privacidade) ou, para um arquivo só, a API
   `social_metadata.normalize(path, home)`. O normalizador deriva `og:title`, `twitter:title` e o `name`/`headline` do JSON-LD
   do `<h1>`, e reproduz a `description` (sem ponto final) em Open Graph, Twitter e JSON-LD — **`<title>` ele não inventa**.
4. Abrir o card em `docs/index.html` (ordem **mais recente primeiro**, `data-tags`, `data-summary` alinhado à meta description).
5. Regenerar o feed: `python tools/generate_feed.py` (o feed é construído **a partir dos cards do índice**, com `<enclosure>` dos
   bytes reais do PNG). Conferir o `<loc>` novo em `docs/sitemap.xml` — sem `<lastmod>`.
6. Rodar os quatro portões (§9). Nada de commit sem eles verdes.
7. Atualizar as contagens em `README.md` e registrar o lote em `MEMORIA.md` (data, medições, o que ficou fora).
8. Commit **só com caminhos explícitos** (proibido `git add .` / `-A`) e push quando o dono autorizar.
   Para não disparar a publicação LinkedIn num lote que não é de lançamento, escrever `[skip linkedin]` na mensagem.

## 9. Portões locais (obrigatórios antes de qualquer lote)

```bash
python tools/validate_site.py                 # estrutura do índice, capas, feed, sitemap, smoke test HTTP
python tools/validate_social_metadata.py       # contrato de metadados, canonical e JSON-LD de todas as URLs
python test_blog.py                            # offline-first, caminhos relativos, semântica
git diff --check                               # espaço/EOL no lote
```

Assinatura do verde, remeendida em **15/12/2026**:

| Portão | Saída esperada |
|---|---|
| `tools/validate_site.py` | `Verificações aprovadas: 963` + `APROVADO … sem avisos` |
| `tools/validate_social_metadata.py` | `OK: 154 URLs; 152 BlogPosting; 154 WebPage; …` |
| `test_blog.py` | `ALL ACTIVE BLOG FILES PASSED` |
| `git diff --check` | exit **0** |

Armadilhas conhecidas:

- O `validate_site.py` sobe um servidor HTTP local efêmero — a mensagem `HTTP smoke test: http://127.0.0.1:PORT/` é o instrumento, não um serviço a preservar.
- Para validar um preview no ar: `python tools/validate_site.py --url https://retro.caracore.com.br/`.
- `pytest -q` coleta **13** testes; `python test_blog.py` percorre **363** verificações (medido em 15/12/2026). A régua da casa é o script.
- Com `core.autocrlf=true` e sem `.gitattributes`, os avisos `LF will be replaced by CRLF` são **ruído padrão** da estação, não falha de portão.
- Higiene exigida em todo arquivo tocado: UTF-8 **sem BOM**, **0 CR** (medir com `tr -cd '\r' | wc -c`, não com `grep -c`), **0 U+FFFD**.
- O validador **não** confere ordem de títulos nem veracidade de número de versão: isso é do agente, e a prova é medir na fonte.

## 10. Esteira e publicação

- **Deploy:** `.github/workflows/deploy.yml` — `validate` → `deploy` (`needs: validate`) → `publish-linkedin` (`needs: deploy`).
  Grupo de concorrência `pages` com `cancel-in-progress: false`. O deploy **aborta** se o validador não fechar verde.
- **LinkedIn (canal pessoal, único automatizado):** `tools/publish_linkedin.py` com ledger `linkedin_published.json`;
  modos `--latest`, `--article N` (via `workflow_dispatch`, input `article`) e `--due-today`, que só seleciona dentro da janela
  `SCHEDULE_START`/`SCHEDULE_END` do script. Headers `LinkedIn-Version` obrigatório; capa sobe pela Images API (não há scraping);
  **nunca** colar URL solta no corpo; token e URN só como secret.
- **LinkedIn da empresa:** cortado da esteira em 24/11/2026 (os secrets nunca existiram; o job passava verde em dry-run sem postar).
  `linkedin_company_published.json` é registro histórico sem escritor.
- **Facebook:** **zero automação** desde 24/11/2026. Agendamento à mão nas ferramentas da Meta; `facebook_publication_history.json`
  é atualizado à mão, com link e data reais. Nada neste repo chama a Graph API.

## 11. Campanhas na Sala (`docs/linkedin/`, `docs/facebook/`, `docs/instagram/`, `docs/regis/`)

- São **artefatos de trabalho**, não páginas do blog: `noindex, nofollow` e canonical para `tools.caracore.com.br/sala/…`.
- Não entram no índice, no feed nem no sitemap.
- **Teto do LinkedIn: 3.000 caracteres.** Medir **só** o corpo (`div.post-text`), parágrafo a parágrafo, e somar os saltos:
  **CRLF duplo** entre parágrafos se a colagem sair do Windows, **LF** se sair de outro lugar — e as hashtags coladas no fim.
  Registrar o número **e** a margem no bloco «Medida do texto» do artefato. Margem curta é decisão editorial, mas nunca abaixo de ~25.
- Se faltar espaço, **cortar parágrafo** e não estourar o teto. A margem final se registra no bloco; se ela encolheu em relação
  ao lote anterior, diz-se o que foi cortado para pagar o acréscimo.
- Todo artefato de campanha fecha com o estado medido (data, release, SHA por trás de cada número) e com os gates aplicáveis nomeados.

## 12. Homologação em navegador (roteiro da casa)

Este repositório não tem esteira de navegador: o que o `validate_site.py` não mede (aparência, interação, contraste, layout
responsivo) só se prova com a mão no mouse. Homologar é **somente leitura** — não se corrige durante a homologação, e não se
declara passado o que não foi observado.

1. **Escopo** — registrar URL, páginas/jornadas avaliadas, navegador disponível e data. Sem preview, dizer que é limitação e
   validar o que der no repositório.
2. **Renderização e conteúdo** — carregamento sem erro de rede nem de console; título, data, capa, descrição, categoria, links e
   artigo em destaque coerentes com a ordem cronológica; procurar imagem quebrada, corte impróprio, texto truncado, sobreposição
   e falha de fonte local.
3. **Responsividade** — no mínimo desktop (1440 px), tablet (800 px) e mobile (390 px); rolagem horizontal não intencional,
   alvos de toque e colunas fora do breakpoint.
4. **Interações** — ida e volta índice/artigo, busca, filtros por assunto/categoria, reset e estado sem resultado; teclado continua
   usável e nada relevante fica inacessível.
5. **Acessibilidade e SEO** — hierarquia de títulos, landmark principal, nomes acessíveis, `alt` pertinente, foco visível; uma checagem
   manual **não** homologa conformidade WCAG integral.
6. **Automatizados** — rodar `test_blog.py` e os portões do §9 e registrar o resultado real, incluindo avisos preexistentes; nunca
   contornar ou reescrever teste para obter aprovação.
7. **Decisão** — cada área como **Aprovada / Reprovada / Não verificada**; o veredito final como **Aprovado / Aprovado com ressalvas /
   Reprovado**, com justificativa na evidência. Área crítica não verificada impede aprovação sem ressalvas.

Relatório: decisão, URL e escopo, ambiente e data; tabela de cobertura por área; defeitos ordenados por severidade
(**Bloqueador / Alta / Média / Baixa**) com passos, resultado atual, esperado e evidência; e a lista explícita de ressalvas e
itens não verificados.

## 13. Arquivos ignorados que importam

`.gitignore` tem `*.txt` (com exceção de `docs/robots.txt`), `*.pyc`, `__pycache__/` e `.pytest_cache/` — as duas pastas de cache
entraram explícitas em 15/12/2026; antes disso `.pytest_cache/` só sumia porque o pytest escreve um `.gitignore` dentro dela.
Efeito colateral a conhecer: dos **12** registros de prompt em `docs/articles/assets/prompts/*.txt`, **11 não estão no Git** — só
existem nesta estação (um — o do artigo 116 — entrou em `fe88cd5`, de 09/06/2026, antes da regra `*.txt`, que só chegou em
`df8a765`, de 08/09/2026; o que já está no índice o Git continua rastreando).
Se a proveniência das capas tiver de sobreviver ao disco, o conserto é uma linha (`!docs/articles/assets/prompts/*.txt`)
mais um commit dos arquivos; é decisão do dono, não deste manual.

## 14. Estado medido desta revisão (15/12/2026)

- **152** artigos em `docs/articles/` · **154** `<loc>` no sitemap (152 artigos + índice + privacidade) · **152** `<item>` no feed.
- Artefatos de Sala com `noindex`: **21** em `docs/facebook/`, **30** em `docs/regis/`, **8** em `docs/linkedin/`, **7** em `docs/instagram/`.
- Portões da tabela §9 fecharam verdes nesta data.
- Arquivos de instrução presos a ferramenta, nesta data: **0** de substância. `.cursor/` (com o `project-memory.mdc`) e `.agents/`
  foram removidos do índice e do disco; restam **2** ponteiros de três linhas exigidos pela descoberta automática do GitHub (§3.2):
  `.github/copilot-instructions.md` e `.github/agents/qa-homologacao.agent.md`. Nenhum dos dois guarda regra — só mandam ler este
  arquivo. Podem ser apagados se o dono preferir zero arquivo de ferramenta; o conteúdo já todo existe aqui.
