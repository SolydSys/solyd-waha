# WAHA

<p align="center">
  <img src="./logo.png" style='border-radius: 50%' width='150'/>
</p>

**WAHA** — **W**hats**A**pp **H**TTP **A**PI é uma API REST que você pode
instalar em seu próprio servidor e executar em menos de cinco minutos.

> [!NOTE]
> Este repositório é um fork público mantido pela
> [SolydSys](https://github.com/SolydSys). O projeto oficial é desenvolvido por
> [devlikeapro/waha](https://github.com/devlikeapro/waha). Consulte o
> [guia de manutenção da SolydSys](docs/GUIA-SOLYDSYS.md) antes de atualizar ou
> personalizar este fork.

[![Downloads no Docker](https://img.shields.io/docker/pulls/devlikeapro/waha)](https://hub.docker.com/r/devlikeapro/waha)

- Documentação oficial: [https://waha.devlike.pro/](https://waha.devlike.pro/)
- Exemplo do Dashboard: [https://waha.devlike.pro/dashboard](https://waha.devlike.pro/dashboard)
- Exemplo do Swagger: [https://waha.devlike.pro/swagger](https://waha.devlike.pro/swagger)
- Fork da SolydSys: [https://github.com/SolydSys/solyd-waha](https://github.com/SolydSys/solyd-waha)

## Sumário

<!-- toc -->

- [Início rápido](#início-rápido)
  - [Requisitos](#requisitos)
  - [Envie sua primeira mensagem](#envie-sua-primeira-mensagem)
    - [1. Baixe a imagem](#1-baixe-a-imagem)
    - [2. Execute a API HTTP do WhatsApp](#2-execute-a-api-http-do-whatsapp)
    - [3. Inicie uma nova sessão](#3-inicie-uma-nova-sessão)
    - [4. Obtenha e escaneie o QR Code](#4-obtenha-e-escaneie-o-qr-code)
    - [5. Obtenha a captura de tela](#5-obtenha-a-captura-de-tela)
    - [6. Envie uma mensagem de texto](#6-envie-uma-mensagem-de-texto)
  - [O que fazer agora?](#o-que-fazer-agora)
- [Desenvolvimento](#desenvolvimento)
  - [Inicie o projeto](#inicie-o-projeto)

<!-- tocstop -->

## Início rápido

### Requisitos

O único requisito é ter o Docker instalado. Siga as
<a href="https://docs.docker.com/get-docker/" target="_blank" rel="noopener">instruções oficiais de instalação do Docker</a>.

Depois da instalação, siga as etapas abaixo para enviar sua primeira mensagem
de texto ao WhatsApp por meio da API HTTP.

### Envie sua primeira mensagem

Estas etapas permitem enviar sua primeira mensagem de texto pela API HTTP do
WhatsApp.

#### 1. Baixe a imagem

Com o [Docker](https://docs.docker.com/get-docker/) instalado, baixe a imagem
oficial do WAHA:

```bash
docker pull devlikeapro/waha
```

Para o **➕ WAHA Plus**, autentique-se e baixe a imagem correspondente:

```bash
docker login -u devlikeapro -p {KEY}
docker pull devlikeapro/waha-plus
docker logout
```

Saiba como obter acesso ao
[**➕ WAHA Plus**](https://waha.devlike.pro/docs/how-to/waha-plus/).

#### 2. Execute a API HTTP do WhatsApp

Execute a API HTTP do WhatsApp:

```bash
docker run -it --rm -p 3000:3000/tcp --name waha devlikeapro/waha

# O comando exibe os logs; a última linha deve ser:
# WhatsApp HTTP API is running on: http://[::1]:3000
```

Abra [http://localhost:3000/](http://localhost:3000/) no navegador para acessar
a documentação da API no Swagger.

#### 3. Inicie uma nova sessão

Para iniciar uma sessão, mantenha por perto o celular que possui o aplicativo
WhatsApp instalado.

Consulte também as
<a href="https://faq.whatsapp.com/381777293328336/?helpref=hc_fnav" target="_blank">instruções do WhatsApp para conectar um aparelho</a>.

No Swagger, localize `POST /api/sessions`, clique em **Try it out** e depois em
**Execute**.

Exemplo de payload:

```json
{
  "name": "default"
}
```

No WAHA Plus, valores diferentes para `name` permitem iniciar múltiplas sessões
(contas do WhatsApp) em um único contêiner Docker.

#### 4. Obtenha e escaneie o QR Code

Localize `GET /api/screenshot` e execute a requisição para exibir o QR Code.

**Escaneie o QR Code usando o aplicativo WhatsApp do celular.**

#### 5. Obtenha a captura de tela

Alguns segundos depois de escanear o QR Code, execute novamente
`GET /api/screenshot`. A requisição exibirá uma captura da instância do
WhatsApp. Se a captura estiver disponível, a sessão está pronta para enviar
mensagens.

#### 6. Envie uma mensagem de texto

Localize `POST /api/sendText` no
[Swagger](http://localhost:3000/) e informe o `chatId`. Use o número de telefone
no formato internacional, sem o símbolo `+`, e acrescente `@c.us` ao final.

Para o número `12132132131`, o `chatId` será `12132132131@c.us`.

Exemplo de payload:

```json
{
  "chatId": "12132132130@c.us",
  "text": "Olá!",
  "session": "default"
}
```

Também é possível enviar uma requisição `POST` usando `curl`:

```bash
# Número de telefone sem o símbolo +
export PHONE=12132132130
curl -d "{\"chatId\": \"${PHONE}@c.us\", \"text\": \"Olá pelo WhatsApp HTTP API\" }" -H "Content-Type: application/json" -X POST http://localhost:3000/api/sendText
```

### O que fazer agora?

[Consulte a documentação oficial completa do WAHA.](https://waha.devlike.pro/docs/overview/introduction/)

## Desenvolvimento

### Inicie o projeto

1. Clone o fork da SolydSys e acesse a branch de customizações:

   ```bash
   git clone https://github.com/SolydSys/solyd-waha.git
   cd solyd-waha
   git switch solyd
   ```

2. Verifique se você está usando Node.js 22 ou superior. Consulte
   [.nvmrc](/.nvmrc) para confirmar a versão.

3. Instale os pré-requisitos do **whatsapp-rust-bridge**:

   ```bash
   # Bun usado pelos scripts de preparação do whatsapp-rust-bridge
   curl -fsSL https://bun.sh/install | bash -s -- bun-v1.3.9

   # Toolchain nightly do Rust usado pelo whatsapp-rust-bridge
   curl -fsSL https://sh.rustup.rs | bash -s -- -y --default-toolchain nightly-2026-01-30
   rustup target add wasm32-unknown-unknown
   cargo install wasm-pack --vers 0.14.0 --locked
   ```

4. Execute os comandos:

   ```bash
   # Instale as dependências
   yarn install
   # Obtenha e compile os arquivos proto
   yarn gows:proto
   # Inicie o projeto
   yarn start
   # Abra http://localhost:3000
   ```

Para atualizar o fork ou iniciar uma customização, siga o
[guia de manutenção da SolydSys](docs/GUIA-SOLYDSYS.md).
