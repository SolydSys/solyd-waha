# Guia da SolydSys para manutenção do fork WAHA

## Finalidade do fork

O repositório público
[`SolydSys/solyd-waha`](https://github.com/SolydSys/solyd-waha) permite que a
SolydSys traduza e personalize o WAHA enquanto continua recebendo atualizações
do projeto oficial [`devlikeapro/waha`](https://github.com/devlikeapro/waha).

Este fork não torna a SolydSys responsável pelo desenvolvimento ou suporte do
WAHA oficial.

## Responsabilidades

- **WAHA oficial:** código-base, releases, documentação oficial e imagens
  `devlikeapro/waha`.
- **SolydSys:** traduções, integrações e customizações mantidas neste fork.
- **Contribuidor:** preservar os créditos e a licença do upstream, validar suas
  mudanças e não enviar segredos ao repositório público.

## Estratégia de branches

- `core`: espelho limpo de `devlikeapro/waha:core`. Não faça commits exclusivos
  da SolydSys nesta branch.
- `solyd`: branch padrão, usada para integrar traduções e customizações.
- `feature/<nome>`: desenvolvimento de uma funcionalidade a partir de `solyd`.
- `fix/<nome>`: correção própria da SolydSys a partir de `solyd`.

Atualizações oficiais entram primeiro em `core` e depois são mescladas em
`solyd`. Assim, o histórico do upstream permanece separado das mudanças da
SolydSys.

## Clonar e configurar os remotes

```bash
git clone https://github.com/SolydSys/solyd-waha.git
cd solyd-waha
git remote add upstream https://github.com/devlikeapro/waha.git
git fetch upstream
git switch solyd
```

Confira a configuração:

```bash
git remote -v
```

O remote `origin` deve apontar para `SolydSys/solyd-waha`, enquanto `upstream`
deve apontar para `devlikeapro/waha`. Se `upstream` já existir com uma URL
incorreta, ajuste-o:

```bash
git remote set-url upstream https://github.com/devlikeapro/waha.git
```

## Receber atualizações do WAHA oficial

Antes de sincronizar, confirme que o worktree está limpo com `git status`. Em
seguida, execute:

```bash
git fetch upstream
git switch core
git merge --ff-only upstream/core
git push origin core
git switch solyd
git merge core
git push origin solyd
```

O uso de `--ff-only` impede que commits próprios sejam introduzidos
acidentalmente em `core`. Se o merge em `solyd` gerar conflitos, resolva-os
nessa branch, preserve as adaptações necessárias e execute novamente as
validações do projeto antes do push.

## Desenvolver modificações da SolydSys

Atualize `solyd` e crie uma branch temporária:

```bash
git switch solyd
git pull --ff-only origin solyd
git switch -c feature/<nome>
```

Para uma correção, use `git switch -c fix/<nome>`. Faça commits pequenos e
descritivos, valide a alteração e integre-a novamente em `solyd` por pull
request ou merge revisado. Nunca use `core` como base para uma mudança exclusiva
da SolydSys.

## Validação antes da integração

Antes de integrar ou publicar uma mudança:

1. revise `git status` e `git diff`;
2. execute `git diff --check`;
3. rode os testes e linters relacionados aos arquivos alterados;
4. confirme que não há credenciais, tokens ou dados de clientes no diff;
5. verifique se links, exemplos e variáveis de ambiente continuam válidos.

## Imagens Docker

Enquanto a SolydSys não publicar e validar uma imagem própria, os exemplos deste
fork devem continuar usando as imagens oficiais:

```text
devlikeapro/waha
devlikeapro/waha-plus
```

Altere os exemplos do README somente depois que a imagem da SolydSys estiver
publicada, testada e tiver um processo definido para incorporar novas versões
do upstream.
