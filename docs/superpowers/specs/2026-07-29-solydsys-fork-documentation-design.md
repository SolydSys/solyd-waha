# Documentação do fork SolydSys do WAHA

## Objetivo

Disponibilizar o fork público `SolydSys/solyd-waha` com uma apresentação em
português do Brasil e um guia curto de manutenção da SolydSys, sem romper a
relação com `devlikeapro/waha` nem substituir, neste momento, a imagem Docker
oficial.

## Escopo

- Traduzir integralmente o `README.md` raiz para português do Brasil.
- Identificar claramente o repositório como um fork mantido pela SolydSys.
- Preservar os créditos, a licença e os links para o projeto e a documentação
  oficiais do WAHA.
- Manter `devlikeapro/waha` e `devlikeapro/waha-plus` nos exemplos Docker.
- Incluir comandos de clonagem que apontem para `SolydSys/solyd-waha`.
- Criar `docs/GUIA-SOLYDSYS.md` com o fluxo de branches, remotes, sincronização,
  desenvolvimento e futura publicação de imagem própria.
- Não alterar código-fonte nem traduzir `examples/python/README.md` nesta etapa.

## Estratégia de branches

- `core`: espelho limpo da branch `core` do upstream. Não recebe modificações
  exclusivas da SolydSys.
- `solyd`: linha principal das traduções e customizações da SolydSys. Será a
  branch padrão do fork.
- `feature/<nome>` ou `fix/<nome>`: branches temporárias criadas a partir de
  `solyd` e integradas novamente por pull request ou merge revisado.

As atualizações oficiais entram primeiro em `core` por fast-forward a partir de
`upstream/core`. Em seguida, `core` é mesclada em `solyd`. Conflitos em arquivos
customizados, especialmente no `README.md`, são resolvidos em `solyd`, sem
reescrever a história do upstream.

## README em português

O `README.md` manterá a estrutura funcional do documento oficial:

1. nome, logotipo e definição do WAHA;
2. aviso de manutenção do fork pela SolydSys e link para o upstream;
3. links para documentação, dashboard e Swagger oficiais;
4. início rápido, requisitos e envio da primeira mensagem;
5. comandos Docker usando as imagens oficiais;
6. preparação do ambiente de desenvolvimento;
7. link para o guia da SolydSys.

Termos técnicos, nomes de endpoints, variáveis de ambiente, comandos, exemplos
JSON e nomes de produtos permanecem inalterados. O texto explicativo e os
comentários dos exemplos serão traduzidos.

## Guia curto da SolydSys

`docs/GUIA-SOLYDSYS.md` conterá:

- propósito e limites do fork;
- responsabilidade do upstream e da SolydSys;
- papel de cada branch;
- clonagem e configuração de `origin` e `upstream`;
- sequência de comandos para atualizar `core` e mesclá-la em `solyd`;
- criação de branches para alterações próprias;
- validações mínimas antes de integrar mudanças;
- indicação de que as imagens atuais são oficiais do WAHA;
- orientação para trocar os exemplos somente depois que uma imagem SolydSys
  estiver publicada e validada.

## Sincronização

O fluxo documentado será:

```bash
git fetch upstream
git switch core
git merge --ff-only upstream/core
git push origin core
git switch solyd
git merge core
git push origin solyd
```

Esse procedimento preserva o histórico oficial em `core` e mantém as mudanças
da SolydSys como commits separados em `solyd`.

## Validação

- Conferir que todos os links Markdown locais existem.
- Conferir que URLs oficiais continuam apontando para `devlikeapro/waha` e
  `waha.devlike.pro`.
- Conferir que comandos Docker continuam usando `devlikeapro/waha`.
- Conferir que os comandos Git usam `SolydSys/solyd-waha` como `origin` e
  `devlikeapro/waha` como `upstream`.
- Revisar a tradução para preservar o significado técnico e a formatação.
- Confirmar que apenas documentação foi alterada.

## Publicação

Após a validação, a branch `solyd` será enviada ao fork e configurada como
branch padrão. A branch `core` permanecerá disponível para sincronização direta
com o upstream.
