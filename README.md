# consent-scan check (GitHub Action)

Fail a pull request when your site loads a tracker, pixel or embed without cookie consent.

It runs [consent-scan](https://github.com/cdpas/consent-scan) on your built site:

1. **Static check**: every third-party script, iframe and pixel in the build is a known service and waits for consent; the generated banner config and cookie policy are up to date.
2. **Browser check**: loads the built pages in Chrome and fails if anything third-party is contacted before the visitor chooses, or after "Reject all".

The result also appears in the job summary.

## Usage

Your project needs a `consent.config.json` (`npx consent-scan init` creates it).

```yaml
name: Consent check
on: [pull_request]

jobs:
  consent:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: cdpas/consent-scan-action@v1
```

That installs dependencies with `npm ci`, builds with `npm run build` and runs both checks.

### Options

| Input | Default | What it does |
|---|---|---|
| `working-directory` | `.` | Folder with `package.json` and `consent.config.json` |
| `node-version` | `22` | Node.js version |
| `node-version-file` | | Use this file instead, for example `.nvmrc` |
| `install` | `npm ci` | Install command; empty to skip |
| `build` | `npm run build` | Build command; empty to skip (Nuxt: `npm run generate`) |
| `runtime` | `true` | Run the browser check too |
| `url` | | Check a deployed site in the browser instead of the build |
| `live` | `false` | With `url`: let the tags really run, and fail for a service that the banner and the policy do not list |
| `version` | `latest` | consent-scan version, when the project does not have it installed |

### Examples

Nuxt (static generate) with the Node version from `.nvmrc`:

```yaml
      - uses: cdpas/consent-scan-action@v1
        with:
          node-version-file: .nvmrc
          build: npm run generate
```

pnpm (Yarn works the same way, with its own commands):

```yaml
      - uses: cdpas/consent-scan-action@v1
        with:
          install: npx pnpm@10 install --frozen-lockfile
          build: npx pnpm@10 run build
```

Check the live site every night:

```yaml
on:
  schedule: [{ cron: "0 3 * * *" }]
jobs:
  consent:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7   # for consent.config.json and consent/
      - uses: cdpas/consent-scan-action@v1
        with:
          url: https://example.com/
          live: true
```

`live: true` also finds what somebody adds in Google Tag Manager after the deploy. It needs the `consent/` folder in the repository, and each run counts as a few visits in your statistics. Without it, third-party requests are recorded and blocked, so tags that other tags load are not seen.

To get an issue instead of a failed run, use the [scheduled check](https://github.com/cdpas/consent-scan/blob/main/docs/scheduled-check.md) of consent-scan.

## Notes

- Runs on Ubuntu runners, which have Chrome installed. Elsewhere set `CHROME_PATH`.
- Nothing is written to your repository; `playwright-core` is installed only for the run.
- consent-scan is a technical check, not legal advice.

## License

MIT
