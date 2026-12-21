<p align="center">
  <img src="icon.png" alt="Logo Emoji Programming Languages Badges" width="128">
</p>

<h1 align="center">Emoji Programming Languages Badges</h1>

<p align="center">Selos de linguagens e ferramentas para o seu README, direto pelo autocompletar do Markdown.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.3-0078D4"></a>
  <a href="https://github.com/estevam5s/emoji-programming-languages-badges/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/emoji-programming-languages-badges/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.28.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.emoji-programming-languages-badges">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/emoji-programming-languages-badges/issues">Problemas</a>
</p>

Em um arquivo Markdown, digite o nome da tecnologia e a extensão insere o ícone dela. Com o prefixo `badge-` vêm os selos de ação: seguir, doar, instalar, licença, conversar. Serve para o perfil do GitHub e para a lista de tecnologias de um projeto.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Prévia](#prévia)
- [Atalhos](#atalhos)
- [Bom saber](#bom-saber)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Emoji Programming Languages Badges** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.emoji-programming-languages-badges
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/emoji-programming-languages-badges/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.emoji-programming-languages-badges) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em Markdown.
2. Digite um prefixo da lista, por exemplo `ableton`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Prévia

![Alguns dos ícones disponíveis](docs/icones.png)

## Atalhos

São **234 atalhos**. Abaixo, os primeiros de cada grupo; a lista inteira está em [docs/ATALHOS.md](docs/ATALHOS.md).

### Markdown

196 atalhos em Markdown.

| Prefixo | O que insere |
|---|---|
| `ableton` | Ícone de Ableton |
| `activitypub` | Ícone de ActivityPub |
| `actix` | Ícone de Actix |
| `adonis` | Ícone de Adonis |
| `aftereffects` | Ícone de AfterEffects |
| `aiscript` | Ícone de AiScript |
| `alpinejs` | Ícone de AlpineJS |
| `androidstudio` | Ícone de AndroidStudio |

### Selos

38 atalhos em Markdown.

| Prefixo | O que insere |
|---|---|
| `badge-amazon-follow` | Follow author profile on Amazon |
| `badge-angellist-follow` | Follow us on AngelList |
| `badge-buy-me-a-coffee` | Buy me a coffee |
| `badge-chrome-add` | Add to Chrome |
| `badge-copyright` | Copyright |
| `badge-discord-join` | Join the Discord channel |
| `badge-donate-pink-ribbon` | Donate Pink Ribbon |
| `badge-email-me` | Email me |

## Bom saber

Os selos inseridos usam o serviço público [skillicons.dev](https://skillicons.dev), então a imagem precisa de internet para aparecer.

No Markdown, o autocompletar automático vem desligado no VS Code. Aperte `Ctrl+Espaço` depois de digitar o nome, ou ligue nas configurações:

```json
"[markdown]": { "editor.quickSuggestions": { "other": true } }
```

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/emoji-programming-languages-badges.git
cd emoji-programming-languages-badges
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension emoji-programming-languages-badges-0.0.3.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.3 && git push origin v0.0.3`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/emoji-programming-languages-badges/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O pacote parte de um projeto MIT de Clyde D'Souza. O aviso original está no arquivo de licença.
