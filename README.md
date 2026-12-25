# release-workflows

Workflows reutilizáveis de release para os repos do parque — o objetivo é parar
de copiar o mesmo `prepare-release`/`release` em cada repositório.

## Ciclo completo

```
workflow_dispatch (versão)
   └─ node-prepare-release: valida semver → git-cliff → bump → PR
merge da PR em main
   └─ node-tag-release: cria a tag vX.Y.Z quando ela não existe
        └─ node-release: build do scriptc → GitHub Release com o binário
```

O consumidor não tem lógica: cada arquivo só declara `uses:` e os inputs.

### `node-prepare-release.yml`

Abre a PR de release: valida a versão, gera o changelog com git-cliff, roda
`npm version` e sincroniza o `src/version.ts` gerado.

### `node-tag-release.yml`

Entrada do ciclo no push. Em `main`, lê a versão do `package.json` e cria a tag
anotada se ela ainda não existir; se já existir, não publica nada. Em push de
tag, publica aquela tag. Depois chama `node-release.yml`.

A tag é criada aqui, com `GITHUB_TOKEN`, porque um push feito com esse token não
dispara outro workflow — deixar o `release.yml` de tag fazer o trabalho
significaria uma tag criada sem release.

### `node-release.yml`

Roda `npm ci`, `npm run build`, copia o binário para `<tool>-linux-x86_64` e
publica o Release com as notas do changelog. Aceita uma `tag` explícita
(recebida de `node-tag-release`) ou usa a ref que disparou o workflow.

## Consumidor

```yaml
# .github/workflows/prepare-release.yml
name: Prepare Release
on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Versão (ex.: 0.3.0 ou v0.3.0)'
        required: true
        type: string
permissions:
  contents: write
  pull-requests: write
jobs:
  prepare:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/node-prepare-release.yml@v1
    with:
      version: ${{ inputs.version }}
```

```yaml
# .github/workflows/release.yml
name: Release
# Push em main publica quando a versão ainda não tem tag; push de tag publica direto.
on:
  push:
    branches: [main]
    tags: ['v*']
permissions:
  contents: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/node-tag-release.yml@v1
    with:
      tool: varre
      binary: varre-bin
```

Pré-requisitos do repo consumidor: `package.json` com `version` e os scripts
`build`/`typecheck`; `package-lock.json` (o release usa `npm ci`); `src/version.ts`
gerado por `scripts/version.mjs` (o `prebuild` roda o sync); `cliff.toml` e
`CHANGELOG.md`.

Então o release é: dispatch do **Prepare Release** com a versão → merge da PR →
nada mais. A tag e o release saem do merge.

## Rust

Dois caminhos, escolha um por repo:

- **cargo-dist** (`cururu`, `acari`, …): continua com o `release.yml` gerado e o
  `prepare-release` próprio. O dist publica artefatos de várias plataformas e
  cuidar disso aqui seria reimplementar o dist.
- **kit simples**: `rust-prepare-release.yml` + `rust-tag-release.yml`. Publica
  `x86_64-unknown-linux-gnu` e `aarch64-unknown-linux-gnu` compilados em runners
  nativos, em `.tar.gz` com `SHA256SUMS`.

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
    tags: ['v*']
permissions:
  contents: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/rust-tag-release.yml@v1
    with:
      tool: my-tool
```

## Go

`go-prepare-release.yml` + `go-tag-release.yml`. Um módulo Go não carrega versão
própria, então a versão mora num arquivo **`VERSION`** (uma linha, sem `"v"`)
que o prepare-release escreve; a tag continua sendo a identidade do release.

Compila nativo para cada destino — sem CGO, sem emulação:

| GOOS | GOARCH |
|---|---|
| linux | amd64, arm64 |
| darwin | arm64, amd64 |
| windows | amd64 (`.exe`) |

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
    tags: ['v*']
permissions:
  contents: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/go-tag-release.yml@v1
    with:
      tool: go-nats-backup
      package: ./cmd/backup-server ./cmd/backup-once ./cmd/restore-once ./cmd/restore-tui
```

`package` aceita vários pacotes separados por espaço; cada um vira
`<nome-do-pacote>-<goos>-<goarch>` no release (`package: .` usa o `tool`).

## Container (serviço)

Serviço não publica binário: publica imagem. `container-prepare-release.yml` +
`container-tag-release.yml` seguem a mesma regra de tag no merge, e o repo
declara o que o kit não tem como adivinhar.

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
    tags: ['v*']
permissions:
  contents: write
  packages: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/container-tag-release.yml@v1
    with:
      image: ghcr.io/lucaswilliameufrasio/valkey-mcp
      dockerfile: Dockerfile
      context: .
      target: api                       # estágio do multi-stage
      platforms: linux/amd64            # arm64 pede QEMU
      # extra_checkouts: |                # clone irmão antes da build
      #   lucaswilliameufrasio/sqlite-replication ../sqlite-replication
      # build_contexts: |                # compose com checkout irmão
      #   sqlite-replication=../sqlite-replication
```

`build_contexts` sozinho só funciona quando o caminho já existe no runner; use
`extra_checkouts` para trazer o repositório irmão. O clone usa o token do
workflow, que alcança repositório público do mesmo dono; irmão privado precisa
do secret `checkout_token`.

| Input | Para quê |
|---|---|
| `image` | imagem sem tag; padrão `ghcr.io/<repo>` |
| `dockerfile`, `context` | caminho do Dockerfile e contexto da build |
| `target` | estágio do multi-stage (senão vale o último) |
| `build_contexts` | contextos extras `nome=caminho`, um por linha |
| `prepare_command` | shell (`bash -euo pipefail`) no repo antes do buildx: compilar binário cruzado, gerar assets |
| `extra_checkouts` | clona repositórios irmãos antes da build: `owner/repo[@ref] caminho` |
| `build_args` | um `CHAVE=valor` por linha |
| `platforms` | `linux/amd64` por padrão; `arm64` liga o QEMU |
| `create_release` | cria o GitHub Release com o changelog (`true`) |

`GHCR` autentica com o token do workflow. Outro registry passa
`secrets: registry_username` / `registry_password`. A imagem sai com três tags:
`:<versao>`, `:<maior.menor>` e `:latest`.

O `prepare-release` aceita `bump_command` para subir a versão no manifesto do
repo (Cargo.toml, composer.json, package.json), já que só o `VERSION` é
universal.

### Serviço com mais de uma imagem

API, worker, migrator e web no mesmo release, mesma tag e um Release só:
`container-multi-tag-release.yml`. O chamador declara a matriz JSON; cada item
vira um job de buildx em paralelo (mesma regra de tag no merge do
`container-tag-release`, sem ele; o `resolve` é um só).

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
    tags: ['v*']
permissions:
  contents: write
  packages: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/container-multi-tag-release.yml@v1
    with:
      images: |
        {"include": [
          {"image": "ghcr.io/org/app-api", "dockerfile": "Dockerfile.server", "build_args": "APP=api"},
          {"image": "ghcr.io/org/app-worker", "dockerfile": "Dockerfile.server", "build_args": "APP=worker"},
          {"image": "ghcr.io/org/app-migrate", "dockerfile": "Dockerfile.server", "target": "migrator"},
          {"image": "ghcr.io/org/app-web", "dockerfile": "Dockerfile.web.production", "platforms": "linux/arm64"}
        ]}
```

Campos por item: `image` (obrigatório), `dockerfile`, `context`, `target`,
`build_args`, `build_contexts`, `platforms` (padrão `linux/amd64`). O `prepare-release`
continua o mesmo (`container-prepare-release.yml`).

Pacote novo no GHCR nasce **privado**: abra *Package settings* e mude para
público uma vez, senão o `docker pull` sem login falha.

### Pacote que já existe no GHCR

Um pacote criado à mão (PAT) não dá `write` ao `GITHUB_TOKEN` do repositório, e o
push falha com `denied: permission_denied: read_package`. Não há API para a lista
**Manage Actions access** (é só na UI): em cada pacote existente, Package
settings → Manage Actions access → Add Repository (o repo do workflow) → Write.
Pacote criado pelo próprio `GITHUB_TOKEN` já nasce com esse acesso.

Se um build falhar depois de a tag existir, um push em `main` vira no-op; para
republicar aquela tag, o chamador pode declarar `workflow_dispatch:` no
`release.yml` e despachar com `--ref vX.Y.Z` (a ref tipo tag publica direto).

`platforms: linux/amd64,linux/arm64` compila a imagem arm64 sob QEMU no runner
amd64. Em serviço Go com muitas dependências isso levou ~24 min no canário
(`expo-ota-backend`, 17/12/2026) — e em repositório privado os minutos são
cobrados. Se o arm64 não for necessário agora, declare só `linux/amd64`; se for,
o caminho rápido é compilar o binário cruzado no runner amd64 (`go build`
`GOARCH=arm64` ou `cargo-zigbuild`) e copiá-lo num `Dockerfile.runtime` sem
`RUN`, como o `Dockerfile.runtime` do `igarape`.

## Pré-requisitos comuns

- `cliff.toml` (copie de qualquer repo do parque) e `CHANGELOG.md` — o
  prepare-release cria o cabeçalho se o arquivo não existir;
- o push em `main` só publica quando a versão ainda não tem tag, então merge
  comum não gera release;
- em repo público o Actions é gratuito; nada aqui depende de runner pago.
- **Settings → Actions → General → Workflow permissions**: marque “Allow GitHub
  Actions to create and approve pull requests”. Sem isso o `gh pr create` do
  prepare-release falha com *GitHub Actions is not permitted to create or
  approve pull requests*; `default_workflow_permissions` pode ficar em `read`.
  Os prepare-release conferem isso antes e param com a instrução.

## Auditoria

Uma auditoria mantida em repositório privado lista os repos com remoto, quem tem os
dois workflows, quem tem só um e quem não tem nenhum.
