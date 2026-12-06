# Dad & Son TCG Docs

Documentation site built on [Mintlify](https://mintlify.com), with the original GitBook source kept alongside it.

## Layout

| Path | What it is |
| --- | --- |
| `docs.json` | Mintlify site config and navigation |
| `*.mdx`, `documentation/`, `help-center/`, `changelog/`, `api-reference/` | Mintlify pages (file path = URL) |
| `redirects.json` | Redirects for URLs that moved from the GitBook site |
| `images/` | Images used by the Mintlify pages |
| `gitbook/`, `gitbook-docs.yaml` | The GitBook site source, unchanged and published separately |
| `.mintignore` | Keeps the GitBook source out of the Mintlify build |

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) and run it from the repo root, where `docs.json` lives:

```bash
npm i -g mint
mint dev
```

The preview runs at `http://localhost:3000`.

Before pushing:

```bash
mint validate
mint broken-links
```

Both also run in CI on every pull request.

## Editing content

The Mintlify pages and the GitBook pages are separate copies. If a change must appear in both, edit the `.mdx` page at the root and the matching `.md` under `gitbook/`. See `AGENTS.md` for the component mapping between the two.

## Publishing

Publishing is handled by Mintlify's GitHub app: install it from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app) and changes deploy automatically after pushing to the default branch. The GitBook site continues to publish from `gitbook/` through its own Git sync.
