# HappyHackingSpace Actions

[English](README.md) · Kurmancî

GitHub Actionsên hevpar ji bo depoyên HappyHackingSpaceê.

## Auto-merge a Dependabotê

Nûkirinên patch û minor ên Dependabotê gava ku tiştek naşikê merge dike. Yên major ji bo nirxandinê têne hiştin.

```yaml
name: Dependabot

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  checks: read
  contents: write
  pull-requests: write
  statuses: read

jobs:
  auto-merge:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    uses: HappyHackingSpace/actions/.github/workflows/dependabot-auto-merge.yaml@v1
```

PR tenê dema van şertan tê merge kirin:

1. nûkirin ne majoreke semverê be,
2. [`dependabot/compat-checks`](dependabot/compat-checks) derbas bibe: ew her projeya ekosîstema nûkirî saz dike, ava dike û test dike (npm, pnpm, yarn, bun, Go, pip, uv, Docker, Compose),
3. [`pr/wait-checks`](pr/wait-checks) bibîne ku hemû kontrolên din ên li ser PRê derbas dibin. Ji bo ekosîstemên bê kontrola lihevhatinê (GitHub Actions, Gradle, NuGet, Swift, ...) divê herî kêm kontroleke wisa hebe.

Merge `GITHUB_TOKEN` bi kar tînin, ji ber vê yekê workflowên `push` nadin destpêkirin.

Depoyên taybet divê wê li ser runnerên rêxistinê bi xwe bixebitînin, ji ber ku deqeyên GitHub-hosted ji bo wan têne hesabkirin. Her runnerê ku li vir tê dayîn divê demkî (ephemeral) be: kontrola lihevhatinê skrîptên sazkirinê yên girêdayîbûnê dixebitîne, ji ber vê yekê divê makîneyê bi karê ku merge dike re parve neke.

```yaml
jobs:
  auto-merge:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    uses: HappyHackingSpace/actions/.github/workflows/dependabot-auto-merge.yaml@v1
    with:
      runs-on: hhs
```
