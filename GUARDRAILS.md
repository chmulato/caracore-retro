# GUARDRAILS — contrato compartilhado anti-lock-in

> Arquivo neutro e versionado, legível por qualquer ferramenta ou agente de IA. Replica os guardrails transversais da Cara Core Informática (CNPJ 23.969.028/0001-37) para que a fronteira não dependa da memória de uma IDE. As **regras de operação** (como publicar, quais portões rodar, que formato seguir) estão em [`AGENTS.md`](AGENTS.md); este arquivo é só a **cerca** — o que não se faz, mesmo com o portão verde. Divergência com o Dono do Negócio se reporta, não se reescreve sozinho.

## 1. Papel deste repositório

- **Superfície:** portal Retrô (`retro.caracore.com.br`) — frente **Site Builder**.
- **Cerca:** `docs/` e os ativos editoriais do portal. Nada de código de aplicação de produto.

## 2. Separação de superfícies (vitrine × aplicação)

- **Site Builder** — responsável exclusivo por vitrines, páginas comerciais e técnicas públicas (`docs/`, `docs/index.html`, `docs/tecnico.html`), site institucional (`caracore-site`), loja (`caracore-loja`), wiki (`caracore-wiki`), portal Retrô e blogs. Proibido alterar código-fonte de aplicação, testes ou rotinas internas de build.
- **Product Builders** (`Eco Builder`, `Gasparzinho Builder`, `Gaspar Builder`, `Ink Builder`, `PDV Builder`, `RU Builder`, `CSO Transport Builder`, `CSO Frota Builder`, `Hub Builder`) — responsáveis exclusivos por código-fonte, testes, scripts de build e documentação técnica interna (`BUILD.md`, especificações internas) do respectivo produto. Proibidos de editar, criar, mover, apagar ou executar `git add` em vitrines, lojas, wiki ou `docs/` de superfície pública.
- Conflito de fronteira se resolve pelo dono da cerca do repositório, nunca por costume da ferramenta.

## 3. Regra de parada (break) e isolamento

- Ao detectar arquivo modificado ou não rastreado fora da própria cerca: **parar**. Não reverter, não comitar, não apagar o trabalho alheio; reportar ao Dono do Negócio.
- Manter os demais repositórios com `0` alterações e nunca usar `git add .` nem `git add -A`; só caminhos explícitos entram no lote.
- Proibido `git reset --hard`, `git clean`, `--force` e qualquer reescrita de história publicada.

## 4. Segredos e releases

- Proibido criar tags, publicar ou promover releases, alterar `latest.json` ou o canal de atualização sem autorização explícita.
- Proibido acessar `E:\CC_KEYS`, cofres de chaves e ambientes de produção sem autorização explícita.
- Correção de artefato publicado se faz publicando versão nova; nunca se troca o asset de uma release existente.

## 5. Evidência acima de opinião

- Sem medição (`arquivo:linha`, constante, endpoint, digest) não é fato; documento de memória não é prova de código.
- Estado antes do adjetivo: `publicado`, `pré-release`, `em homologação` ou `roadmap`; data futura só como "planejado para".
- Alegação vencida se corrige no lugar, datada; não se apaga o registro anterior.

## 6. Regra cognitiva

- No máximo **5 a 6 frentes ativas** ao mesmo tempo; acima disso o Dono do Negócio corta.
- Toda entrega encerra com **Resumo de Balcão** de até **3 frases** objetivas.
- Higiene de arquivo: UTF-8 sem BOM, sem `U+FFFD`, EOL limpo, `git diff --check` aprovado e mensagem de commit em ASCII puro.

## 7. Git desta oficina

- Branch de trabalho: `master`. Fluxo: editar a própria cerca, validar, `git add <caminho explícito>`, commit descritivo e `git push` para o remoto correspondente.
- Push é passo explícito e autorizado por pedido; tags e releases ficam fora do fluxo comum.

## 8. Instrução de agente é arquivo aberto

- A instrução deste repositório vive em `AGENTS.md` (raiz). Criar regra em `.cursor/`, `.qoder/`, `.cline/`, `.windsurf/`, `.roo/`, `.aider/` ou em qualquer formato proprietário é **fora de cerca**.
- Arquivo de descoberta automática de ferramenta (ex.: `.github/copilot-instructions.md`, `.github/agents/*.agent.md`) admite
  **ponteiro de até 3 linhas de texto** (cabeçalho e frontmatter do formato não contam); nunca cópia de conteúdo, porque cópia
  envelhece sozinha e diverge do original.
- Caminho absoluto de estação de trabalho (`D:\…`, `/home/…`) não é referência de projeto: referência é `repositório → caminho/relativo`.
- Memória de projeto se grava em texto Markdown versionado (`MEMORIA.md`), com data — nunca em cache de ferramenta, histórico de conversa ou arquivo fora do Git.

## 9. Proibições editoriais do portal

- **Markdown dentro do HTML** (`**negrito**`) — proibido; usar `<strong>`.
- **Chips de `<code>` na prosa** de artigo publicado — proibido; descrever corrida, sem nome de constante nem endereço de função.
- **Placar de bancada** (contagem de testes, verificações, commits, cobertura) em texto publicado — proibido.
- **Ironia ácida e crítica social** nesta vitrine — proibidos; esse registro é do blog pessoal.
- **URL solta no corpo do post LinkedIn** — proibida (a esteira corrói o sublinhado); o link vai no campo próprio do formato.
- **Antecipar instalador, preço ou data** de quem não tem pacote publicado, e **editar a release existente** para corrigir um texto — proibido.
- **Alterar, ocultar ou reordenar artigos por causa da data futura** — o calendário 2026–2027 é canônico e fica visível no índice e no RSS.

## 10. Superfície publicada × superfície de trabalho

- `docs/` **é o site**: o que entra ali é público e indexável. Arquivo de bastidor na raiz (`AGENTS.md`, `GUARDRAILS.md`, `MEMORIA.md`, `ARQUIVO_FACEBOOK.md`, ledgers JSON) não é página e não se linka do site.
- Artefatos de campanha (`docs/facebook/`, `docs/instagram/`, `docs/linkedin/`, `docs/regis/`, `docs/articles/others/`) carregam `noindex, nofollow` e canonical para a Sala — **nunca** entraram no índice, no feed ou no sitemap; quebrar isso é vazamento de bastidor para o buscador.
- O repositório é **público**: nada de segredo, token, chave, e-mail de cliente ou dado pessoal em arquivo rastreado. Identificador público (URN do autor, id da página) é fato, não credencial — mas continua fora do corpo dos textos.
- LGPD: o portal não coleta dado pessoal; nenhuma página nova introduce formulário, rastreio ou CDN sem decisão explícita do dono.

## 11. Registro e verdade

- Todo número citado (versão, data, bytes, digest, contagem) tem de resolver na fonte no momento em que se escreve; se a fonte é outro repositório, citar o SHA e dizer se ele é local ou remoto.
- Registro datado que envelheceu se marca como vencido e se corrige **no lugar**, com a nova medição — não se apaga a frase antiga nem se finge que ela nunca existiu.
- Um portão verde prova o que o portão mede. Aparência, interação e veracidade de afirmação de produto não são consequência do `validate_site.py`: ou se medem à parte, ou se declaram não verificados.
