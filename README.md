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

- [Em números](#em-números)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Prévia](#prévia)
- [Atalhos](#atalhos)
- [Bom saber](#bom-saber)
- [Como funciona](#como-funciona)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Atalhos de código | 234 |
| Linguagens dos atalhos | Markdown |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | não, só arquivos de dados |
| VS Code mínimo | 1.28.0 |
| Versão | 0.0.3 |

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

## Como funciona

Não há código rodando: o próprio VS Code lê os arquivos JSON e mostra os atalhos. Por isso a extensão não deixa o editor mais lento.

```mermaid
flowchart LR
  A[Você digita o prefixo] --> B[VS Code procura nos atalhos]
  B --> C[Lista de sugestões]
  C -->|Tab ou Enter| D[Código inserido]
  D -->|Tab| E[Próximo campo]
```

## Estrutura do repositório

```text
emoji-programming-languages-badges/
├── .github/               integração e publicação (1 arquivo)
├── docs/                  documentação completa (2 arquivos)
├── icons/                 ícones (319 arquivos)
├── scripts/               conferência antes de publicar (1 arquivo)
├── snippets/              atalhos em JSON (2 arquivos)
├── CHANGELOG.md           o que mudou em cada versão
├── LICENSE                licença MIT
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O atalho não aparece | Confira a linguagem do arquivo no canto de baixo do editor. Os atalhos valem para Markdown. Se a lista não abrir, aperte `Ctrl+Espaço`. |
| `Tab` não insere | Ative `"editor.tabCompletion": "on"` nas configurações. |
| Outro atalho aparece antes | Use `"editor.snippetSuggestions": "top"` para pôr os atalhos no alto da lista. |

## Perguntas frequentes

**Ela coleta algum dado?**

Não. A extensão não tem código, só arquivos que o VS Code lê.

**Posso mudar um atalho?**

Sim. Na paleta, **Snippets: Configurar Snippets** cria os seus. Se achar que a mudança serve para todos, abra uma issue.

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/emoji-programming-languages-badges/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.emoji-programming-languages-badges`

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

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) · [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) · [Node.js Full Pack](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/emoji-programming-languages-badges/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O pacote parte de um projeto MIT de Clyde D'Souza. O aviso original está no arquivo de licença.
