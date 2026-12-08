# release-workflows

Workflows reutilizáveis de release para os repos do parque — o objetivo é parar
de copiar o mesmo `prepare-release`/`release` em cada repositório.

## Node (scriptc)

O repositório consumidor mantém só um chamador de ~15 linhas:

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
on:
  push:
    tags: ['v*']
permissions:
  contents: write
jobs:
  release:
    uses: lucaswilliameufrasio/release-workflows/.github/workflows/node-release.yml@v1
    with:
      tool: varre
      binary: varre-bin
```

Pré-requisitos do repo consumidor: `package.json` com `version` e os scripts
`build`/`typecheck`; `src/version.ts` gerado por `scripts/version.mjs` (o
`prebuild` roda o sync); `cliff.toml` e `CHANGELOG.md`; tag `vX.Y.Z`.

## Rust

Os repos em Rust com cargo-dist (`cururu`, `acari`, …) continuam com o
`release.yml` gerado e o `prepare-release` próprio: o dist publica artefatos de
várias plataformas, o que este kit Node não cobre. O `prepare-release` deles
pode migrar para um `rust-prepare-release.yml` quando valer a pena.

## Auditoria

`machine-config/docs/release-audit.md` lista os repos com remoto, quem tem os
dois workflows, quem tem só um e quem não tem nenhum.
