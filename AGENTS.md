# Documentation project instructions

## What this repo is

One repository, two documentation systems:

- **Mintlify** (the site the preview renders): `docs.json` plus `.mdx` pages at the repo root. A page's file path is its URL — `documentation/guides/automations.mdx` serves at `/documentation/guides/automations`.
- **GitBook** (the original site): everything under `gitbook/`, driven by `gitbook-docs.yaml` and each section's `SUMMARY.md`.

`gitbook/` and `gitbook-docs.yaml` are listed in `.mintignore`, so Mintlify never parses the GitBook source. That is why both can live side by side — do not remove those entries, or `mint validate` fails on GitBook-only syntax (`{% hint %}`, `{% stepper %}`, card tables).

## Editing content

The two copies are **not** generated from each other. A content change has to be made twice if both sites must show it: the `.mdx` at the root for Mintlify, and the `.md` under `gitbook/` for GitBook. Keep the wording identical.

Use Mintlify components in the `.mdx` files, not the GitBook equivalents:

| GitBook | Mintlify |
| --- | --- |
| `{% hint style="info" %}` | `<Info>` (`success` → `<Check>`, `warning` → `<Warning>`, `danger` → `<Danger>`) |
| `{% stepper %}` / `{% step %}` | `<Steps>` / `<Step title="...">` |
| `{% tabs %}` / `{% tab title="X" %}` | `<Tabs>` / `<Tab title="X">` |
| `{% columns %}` | `<Columns>` / `<Column>` |
| `<details><summary>X</summary>` | `<Accordion title="X">` |
| card tables, `{% content-ref %}` | `<CardGroup>` / `<Card>` |

Frontmatter: `title`, `sidebarTitle`, `description`, `icon`. Do not also add an `# H1` that repeats `title` — `mint validate` reports it as `duplicate-h1`.

## Checks

Run these before considering a content change done (the host has no Node runtime, so run them in the docs container):

```bash
docker compose --project-name app --project-directory "$BASE44_PROJECT_ROOT" \
  -f "$BASE44_CONFIG_ROOT/docker-compose.base44.yml" \
  exec -T docs sh -c 'mint validate && mint broken-links'
```

`mint validate --fix` repairs `duplicate-h1` and a few formatting issues in place. CI (`.github/workflows/docs.yml`) runs `mint validate` and `mint broken-links` on every pull request.

## Known gaps

- The page copy is still GitBook's onboarding template: `example.com`, `yourcompany`, and "Feature description" placeholders remain in the body text. Replace them with real product content; do not treat them as accurate.
- The API reference (`api-reference/index.mdx`) is hand-written from the example request in the source docs. There is no OpenAPI spec in the repo — add one and point `docs.json` at it when the real API exists.
- The old GitBook URLs that changed are redirected in `redirects.json`, referenced from `docs.json`.
