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

Os repos em Rust com cargo-dist (`cururu`, `acari`, …) continuam com o
`release.yml` gerado e o `prepare-release` próprio: o dist publica artefatos de
várias plataformas, o que este kit Node não cobre. O `prepare-release` deles
pode migrar para um `rust-prepare-release.yml` quando valer a pena.

## Auditoria

`machine-config/docs/release-audit.md` lista os repos com remoto, quem tem os
dois workflows, quem tem só um e quem não tem nenhum.
