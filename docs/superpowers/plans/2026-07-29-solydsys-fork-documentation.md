# SolydSys WAHA Fork Documentation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publicar o fork `SolydSys/solyd-waha` com o README raiz em português do Brasil e um guia curto para manter customizações sem perder atualizações do WAHA oficial.

**Architecture:** A branch pública `core` permanece como espelho limpo de `devlikeapro/waha:core`; a branch pública `solyd` concentra traduções e futuras customizações. O README continua usando as imagens Docker oficiais, enquanto o guia documenta a entrada de atualizações por fast-forward em `core` e merge posterior em `solyd`.

**Tech Stack:** Git, GitHub CLI, Markdown, Docker CLI examples

## Global Constraints

- O repositório permanece público em `SolydSys/solyd-waha`.
- `devlikeapro/waha` permanece configurado como remote `upstream`.
- `core` não recebe commits exclusivos da SolydSys.
- `solyd` será a branch padrão e receberá as customizações da SolydSys.
- Os exemplos continuam usando `devlikeapro/waha` e `devlikeapro/waha-plus`.
- Links para `waha.devlike.pro` e créditos do WAHA oficial devem ser preservados.
- Somente o `README.md` raiz e o novo guia da SolydSys serão traduzidos ou criados nesta etapa.
- `examples/python/README.md` e o código-fonte permanecem inalterados.
- Commits de documentação seguem o padrão do upstream: assunto iniciado por `[core]`.

---

### Task 1: Traduzir e adaptar o README raiz

**Files:**
- Modify: `README.md:1-170`
- Reference: `docs/superpowers/specs/2026-07-29-solydsys-fork-documentation-design.md`

**Interfaces:**
- Consumes: estrutura e comandos do README oficial na revisão `79233e09`
- Produces: apresentação principal em pt-BR, link local `docs/GUIA-SOLYDSYS.md` e comandos Docker oficiais preservados

- [ ] **Step 1: Registrar as invariantes antes da edição**

Run:

```bash
test "$(rg -c 'docker pull devlikeapro/waha$' README.md)" -eq 1
test "$(rg -c 'docker pull devlikeapro/waha-plus$' README.md)" -eq 1
test "$(rg -c 'waha\\.devlike\\.pro' README.md)" -ge 4
! rg -q 'SolydSys/solyd-waha|Guia da SolydSys' README.md
```

Expected: PASS; as imagens e links oficiais existem e o conteúdo específico da
SolydSys ainda não existe.

- [ ] **Step 2: Substituir o texto do README pela versão em português**

Editar `README.md` mantendo logotipo, badge, URLs, endpoints, JSON, variáveis de
ambiente e comandos executáveis. A versão final deve conter, nesta ordem:

1. título e definição do WAHA;
2. aviso: “Este repositório é um fork público mantido pela SolydSys”;
3. links para `https://github.com/devlikeapro/waha` e
   `https://github.com/SolydSys/solyd-waha`;
4. links oficiais de documentação, dashboard e Swagger;
5. sumário em português;
6. início rápido completo;
7. seção “O que fazer agora?”;
8. seção “Desenvolvimento”, incluindo:

```bash
git clone https://github.com/SolydSys/solyd-waha.git
cd solyd-waha
git switch solyd
```

9. link “Guia de manutenção da SolydSys” para
   `docs/GUIA-SOLYDSYS.md`.

Traduzir também os comentários dos blocos Bash e o texto do exemplo de mensagem
para “Olá pelo WhatsApp HTTP API”, sem traduzir identificadores técnicos.

- [ ] **Step 3: Validar conteúdo e formatação do README**

Run:

```bash
git diff --check -- README.md
rg -n 'fork público mantido pela SolydSys|devlikeapro/waha|SolydSys/solyd-waha|docs/GUIA-SOLYDSYS\\.md' README.md
test "$(rg -c 'docker pull devlikeapro/waha$' README.md)" -eq 1
test "$(rg -c 'docker pull devlikeapro/waha-plus$' README.md)" -eq 1
! rg -n 'Docker Pulls|Documentation:|Quick start|Requirements|Send your first message|What is next\\?|Start the project' README.md
```

Expected: PASS; o conteúdo explicativo está em português, o fork está
identificado e as imagens oficiais permanecem intactas.

- [ ] **Step 4: Revisar o diff sem alterações fora do README**

Run:

```bash
git diff --stat
git diff -- README.md
```

Expected: apenas `README.md` contém mudanças ainda não commitadas.

- [ ] **Step 5: Commitar a tradução**

```bash
git add README.md
git commit -m "[core] docs: translate README for SolydSys"
```

### Task 2: Criar o guia curto da SolydSys

**Files:**
- Create: `docs/GUIA-SOLYDSYS.md`
- Reference: `docs/superpowers/specs/2026-07-29-solydsys-fork-documentation-design.md`

**Interfaces:**
- Consumes: branches `core` e `solyd`, remotes `origin` e `upstream`
- Produces: procedimento operacional único para sincronização e desenvolvimento no fork

- [ ] **Step 1: Confirmar que o guia ainda não existe**

Run:

```bash
test ! -e docs/GUIA-SOLYDSYS.md
```

Expected: PASS.

- [ ] **Step 2: Criar o guia com responsabilidades e fluxo de branches**

Criar `docs/GUIA-SOLYDSYS.md` com as seguintes seções:

- `# Guia da SolydSys para manutenção do fork WAHA`
- `## Finalidade do fork`
- `## Responsabilidades`
- `## Estratégia de branches`
- `## Clonar e configurar os remotes`
- `## Receber atualizações do WAHA oficial`
- `## Desenvolver modificações da SolydSys`
- `## Validação antes da integração`
- `## Imagens Docker`

O bloco de configuração inicial deve ser:

```bash
git clone https://github.com/SolydSys/solyd-waha.git
cd solyd-waha
git remote add upstream https://github.com/devlikeapro/waha.git
git fetch upstream
git switch solyd
```

Informar que `git remote set-url upstream
https://github.com/devlikeapro/waha.git` deve ser usado se `upstream` já existir
com URL incorreta.

O bloco de sincronização deve ser exatamente:

```bash
git fetch upstream
git switch core
git merge --ff-only upstream/core
git push origin core
git switch solyd
git merge core
git push origin solyd
```

O fluxo de desenvolvimento deve criar branches `feature/<nome>` ou
`fix/<nome>` a partir de `solyd` e proibir commits exclusivos da SolydSys em
`core`. A seção Docker deve declarar que as imagens atuais são mantidas pelo
WAHA oficial e só poderão ser trocadas no README depois que uma imagem SolydSys
for publicada e validada.

- [ ] **Step 3: Validar os contratos do guia**

Run:

```bash
git diff --check -- docs/GUIA-SOLYDSYS.md
rg -n '^## (Finalidade do fork|Responsabilidades|Estratégia de branches|Clonar e configurar os remotes|Receber atualizações do WAHA oficial|Desenvolver modificações da SolydSys|Validação antes da integração|Imagens Docker)$' docs/GUIA-SOLYDSYS.md
rg -n 'git merge --ff-only upstream/core|git merge core|devlikeapro/waha|SolydSys/solyd-waha|feature/<nome>|fix/<nome>' docs/GUIA-SOLYDSYS.md
```

Expected: as oito seções e todos os contratos operacionais são encontrados.

- [ ] **Step 4: Commitar o guia**

```bash
git add docs/GUIA-SOLYDSYS.md
git commit -m "[core] docs: add SolydSys maintenance guide"
```

### Task 3: Executar a validação final da documentação

**Files:**
- Verify: `README.md`
- Verify: `docs/GUIA-SOLYDSYS.md`
- Verify: `docs/superpowers/specs/2026-07-29-solydsys-fork-documentation-design.md`
- Verify: `docs/superpowers/plans/2026-07-29-solydsys-fork-documentation.md`

**Interfaces:**
- Consumes: documentação produzida nas Tasks 1 e 2
- Produces: evidência de que o fork está pronto para publicação sem alterações de código

- [ ] **Step 1: Validar whitespace, links locais e escopo**

Run:

```bash
git diff --check upstream/core...HEAD
test -f logo.png
test -f docs/GUIA-SOLYDSYS.md
test "$(git diff --name-only upstream/core...HEAD | rg -v '^(README\\.md|docs/)' | wc -l)" -eq 0
```

Expected: PASS; não há whitespace inválido, links locais ausentes ou mudanças
fora de `README.md` e `docs/`.

- [ ] **Step 2: Validar links e referências oficiais**

Run:

```bash
for url in \
  https://github.com/devlikeapro/waha \
  https://github.com/SolydSys/solyd-waha \
  https://waha.devlike.pro/ \
  https://hub.docker.com/r/devlikeapro/waha; do
  curl -fsSIL --retry 2 "$url" >/dev/null
done
```

Expected: todos os endpoints respondem sem erro HTTP.

- [ ] **Step 3: Revisar a divergência completa em relação ao upstream**

Run:

```bash
git log --oneline --decorate upstream/core..HEAD
git diff --stat upstream/core...HEAD
git diff upstream/core...HEAD -- README.md docs/
git status --short --branch
```

Expected: apenas commits e arquivos de documentação planejados; worktree limpo.

### Task 4: Publicar `solyd` e defini-la como branch padrão

**Files:**
- Publish: local branch `solyd` to `origin/solyd`
- Update: GitHub repository setting `default_branch`

**Interfaces:**
- Consumes: branch `solyd` validada e repositório `SolydSys/solyd-waha`
- Produces: branch pública padrão `solyd`, mantendo `core` disponível e idêntica ao upstream

- [ ] **Step 1: Confirmar identidade, destino e sincronização da core**

Run:

```bash
gh auth status
test "$(git remote get-url origin)" = "https://github.com/SolydSys/solyd-waha.git"
test "$(git remote get-url upstream)" = "https://github.com/devlikeapro/waha.git"
git fetch origin
git fetch upstream
test "$(git rev-parse core)" = "$(git rev-parse upstream/core)"
```

Expected: conta autenticada com acesso de escrita; remotes corretos; `core`
idêntica a `upstream/core`.

- [ ] **Step 2: Publicar a branch personalizada**

Run:

```bash
git push --set-upstream origin solyd
```

Expected: `origin/solyd` criada e a branch local configurada para rastreá-la.

- [ ] **Step 3: Definir `solyd` como branch padrão**

Run:

```bash
gh repo edit SolydSys/solyd-waha --default-branch solyd
```

Expected: comando concluído sem erro.

- [ ] **Step 4: Verificar o estado publicado**

Run:

```bash
gh api repos/SolydSys/solyd-waha --jq '{full_name,default_branch,fork,parent:.parent.full_name,visibility}'
gh api repos/SolydSys/solyd-waha/branches --paginate --jq '.[].name'
git ls-remote --heads origin core solyd
git status --short --branch
```

Expected:

```json
{
  "default_branch": "solyd",
  "fork": true,
  "full_name": "SolydSys/solyd-waha",
  "parent": "devlikeapro/waha",
  "visibility": "public"
}
```

As branches `core` e `solyd` aparecem no remoto e o worktree permanece limpo.
