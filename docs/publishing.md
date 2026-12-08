---
id: 01M4WNEPZJVB3XX3SGM4VYPCBV
type: page
title: Publishing
description: "Share a document by link or publish a site of them: visibility levels, addresses, a domain and a look of your own, API reference pages from an OpenAPI file, and the markdown, llms.txt, search and MCP server a site serves to agents."
order: 17
updated: 2026-12-08
---

## Three levels

A guest needs an account. Anyone else can read a document you share by link or publish:

- **Private**: only the people in the workspace.
- **Anyone with the link** (`link`): the document has an address of its own, made of its id. It is not listed on the site, and search engines are told not to index it.
- **Public**: the document is on the project's published site, at an address made of its path, with the other published documents in its sidebar, in the site's search, in its `llms.txt` and in the sitemap.

## Where the setting lives

The setting is `visibility` in a document's frontmatter, so it is a commit like any other change, and agents and pull requests see it:

```markdown title="docs/guides/setup.md"
---
id: 01K57Q3M8ZJ0S4V9W2X7Y1AB3C
type: page
title: Setup
visibility: public
---
```

A document without one takes it from the nearest folder whose `index.md` sets one, then from the project's default (`visibility` in `notdocs.config.json`), then from the organization's, which starts private. A folder's index document speaks for the folder, so setting it on the docs root's `index.md` publishes everything under it.

```json title="notdocs.config.json"
{
  "visibility": "public"
}
```

The project and organization defaults cover the documents under the docs root only. The root files (README, AGENTS.md and the rest) and markdown read through `include` globs are published only by a setting of their own or of their folder, so an agent's instructions do not go public with the docs. Templates are never published, and visitors are served the default branch alone.

## Setting it

- On a document, the globe button sets it and shows the address to send.
- On a folder, "Who can read this…" in the sidebar menu sets it on the folder's `index.md`, and creates that file when the folder has none.
- The project's and the organization's defaults are under **Publishing** in the settings.
- From a terminal:

```sh
notdocs publish docs/guides/setup.md public   # one document
notdocs publish docs/guides link              # a folder, on its index.md
notdocs publish docs/guides/setup.md inherit  # drop its own setting
notdocs publish --project-default public      # notdocs.config.json
notdocs publish --org-default link            # the organization's default
notdocs publish docs/guides/setup.md          # who can read it, and where
```

Without a level, `notdocs publish` prints the level, where it came from (the document itself, a folder's index, the project or the organization) and the address. Agents use the same operations: `docs_visibility` reports, and `docs_update` sets the `visibility` key.

## Addresses

On the organization's subdomain, a project's site is under `p`:

- A listed document is at its path under the docs root, without the extension: `docs/guides/setup.md` is `acme.notdocs.dev/handbook/p/guides/setup`. A folder's `index.md` is the folder's address, and the docs root's `index.md` is the site's home, `acme.notdocs.dev/handbook/p`; without one, the home lists the pages.
- A document shared by link is at its id alone, `acme.notdocs.dev/handbook/p/01K57Q3M8ZJ0S4V9W2X7Y1AB3C`, since its path would let anyone who guesses it read it. A public document asked for by its id moves to its path.

The subdomain is also the workspace, so the rest of it still asks people to sign in.

## A domain of your own

An organization's published documents can be served on a domain you own, set from the organization's settings or with `notdocs org domain set docs.acme.com`; the settings and `notdocs org domain status` show the DNS records to create and whether the domain is verified. The domain serves the published site and nothing else: a project's pages are at `docs.acme.com/<project>/<path>`, without the `p`, its root lists the organization's published projects (or opens the one site when there is one), and it has its own `robots.txt` and sitemap. The workspace and sign-in stay on the organization's subdomain.

Once the domain is verified, it is where a page's canonical address and the sitemap point. A domain under notdocs.dev itself is refused, since the organization already has its subdomain there. A custom domain is part of the Pro plan and above; on a plan without one it is kept, unserved, and serves again when the plan includes one.

## What a visitor sees

A visitor reads as a guest of the documents served to them. A link in a published document to a document they may not read keeps its words and loses its address, and the other links point at the published pages. That holds for the page and for its markdown alike: at its `.md` address, to a request for `text/markdown`, and through the site's MCP server and WebMCP tools. Images are served from the documents that show them; a query block lists the published documents it finds; an embedded `![[image.png]]` shows the image. Comments, history and properties are never shown. A change shows on the next visit, and visitors are limited per address, since they have no credential.

## Search results and link previews

Every published page tells search engines and the platforms it is shared on what it is, with nothing to set up:

- **Description**: the page's `description` frontmatter, else its first paragraph, cut where a result trails off.
- **Share card**: Open Graph and X cards with the page's title, description and address. The image is the page's `image` frontmatter (an image in the repository, relative to the page as an image in its text is, or an https URL), else the site's default, else a card drawn from the page's title and the site's name.
- **Structured data**: the organization that publishes the site, the site with its search, the page as a technical article with its last change, and the trail of folders above it that are pages too. A document shared by link gets a card, so its link previews where it is pasted, but no structured data, and is never indexed.

`site` in `notdocs.config.json` sets what every page falls back on. An owner changes it in Settings › Published site, with `notdocs config site`, or through `config.update`:

```json
{
  "site": {
    "description": "How Acme works: onboarding, on-call and the decisions behind them.",
    "image": "assets/cover.png",
    "twitter": "@acme",
    "language": "en-GB",
    "signals": { "search": true, "aiInput": true, "aiTrain": false }
  }
}
```

The description stands in for a home page without one and fills the site's `llms.txt`. The image is a path from the repository root or an https URL; 1200×630 suits every platform. The language is a BCP 47 tag; without one it is the project's search language. `signals` are the [Content Signals](https://contentsignals.org) the site's robots.txt states: whether its pages may be indexed for search, read by AI assistants to answer a question, and used to train AI models. Search and AI answers are allowed and training is not unless you change them. Every project of an organization shares one robots.txt on its subdomain and its custom domain, so it states the strictest choice among them, and a project that turns search off also asks for no indexing on each of its pages.

## Its look

A published site wears notdocs' colours and typeface until its `site` block gives it its own. Three keys set the look, on the subdomain and the custom domain alike; the workspace keeps its own:

- `accent`: a colour as `#rrggbb`, which the site uses where it would use notdocs' own. One colour serves the light and the dark theme, so it must reach a contrast of 3:1 on both; one that does not is refused, with the contrast it reaches.
- `logo`: an image in the repository, as a path from its root, shown before the project's name in the site's header.
- `font`: the site's typeface, one of `geologica`, `google-sans`, `literata`, `lexend` or `atkinson`. Without one, the site uses the app's own.

```json title="notdocs.config.json"
{
  "site": {
    "accent": "#0f766e",
    "logo": "assets/logo.svg",
    "font": "literata"
  }
}
```

An owner sets them in Settings › Published site, with `notdocs config site --accent '#0f766e' --logo assets/logo.svg --font literata`, or through `config.update`. A Free site keeps its "Published with notdocs" line whatever its look.

## API reference pages

An OpenAPI file in the repository can be published as reference pages: an overview of the API (its description, servers, authentication and every operation by tag) and a page per tag with each operation's parameters, request body, responses, fields and examples. Name it under `openapi` in `notdocs.config.json` with the folder its pages go in:

```json title="notdocs.config.json"
{
  "openapi": [{ "spec": "api/openapi.yaml", "path": "reference/api" }]
}
```

`spec` is the file, from the repository root (YAML or JSON, OpenAPI 3.0 or 3.1); `path` is the folder under the docs root, where the overview is `reference/api` and each tag `reference/api/<tag>`. `title` replaces the file's own, and `visibility` is `public` or `private`; without it the pages take what a document in that folder would. List several files to publish several APIs.

The pages are drawn from the file whenever it changes and nothing is written into the repository, so the file stays the only copy. On the published site they sit in the sidebar under the folder you named and are in the sitemap and `llms.txt`, and each has its markdown at its `.md` address; the site's search covers the documents, not these pages. They have no id of their own to keep secret, so `link` publishes nothing: set `public` on the entry to publish them.

In the workspace they open read-only under API reference in the sidebar; change a page by changing the file. Settings › API reference, `notdocs openapi` and the `openapi_list` MCP tool list each file with its pages and anything wrong with it (a file that cannot be read, a `$ref` that leads nowhere, a page whose address a document already has), and `notdocs openapi` exits 1 when anything is, so CI can fail on it. A file that cannot be read keeps only its own pages off the site. `notdocs openapi reference/api/pets` prints a page as markdown, as `openapi_get` does for an agent; in the API they are `openapi.list` and `openapi.get`. The [API reference](https://notdocs.dev/api-reference) page has the details.

## For agents

A published site is for machines as much as for readers, and an agent reads it without a credential, seeing exactly what a visitor sees:

- **Markdown**: every page is also the file it is, frontmatter included, with the links a visitor cannot follow reduced to their words as on the page. Add `.md` to its address (`index.md` for the home, `<id>.md` for a document shared by link), or send an `Accept` header that prefers `text/markdown`. Each page links to its markdown, and its head names it as an alternate.
- **llms.txt**: under the project's base (`/<project>/p/llms.txt` on the subdomain, `/<project>/llms.txt` on a custom domain), listing every listed page by the address of its markdown and naming the site's MCP server.
- **Search**: the search box in the site's header calls `/api/public/search?org=<org>&project=<project>&q=<words>`, which answers JSON to an agent too. It covers the listed pages, by words; a visitor's search never uses embeddings.
- **WebMCP**: a browser that offers WebMCP gets three read-only tools on every page, for its own agent: `notdocs_site_pages`, `notdocs_site_page` and `notdocs_site_search`.
- **MCP server**: every published project is an MCP server any agent connects to without signing in, at `/api/public/mcp/<org>/<project>` on the organization's subdomain, on its custom domain or on notdocs.dev. It offers WebMCP's three read-only tools under shorter names: `site_pages` lists the listed pages, `site_page` returns one as markdown by its address (or a document shared by link by its id), and `site_search` searches the listed pages by words. Requests are limited per address, as a visitor's are, and a project with nothing listed has no server.

```sh
claude mcp add --transport http handbook https://acme.notdocs.dev/api/public/mcp/acme/handbook
```

A document shared by link is served at `<id>.md`, and by `site_page`, to whoever holds the id, and never listed or found. Writing needs a token or a connected app, as on the [agents page](https://notdocs.dev/agents).

## Plans

Every plan publishes a site. On Free its pages end with a "Published with notdocs" line, which Pro and above leave off, and Pro and above serve it on a domain of your own. The [pricing page](https://notdocs.dev/pricing) lists the rest.

This documentation is itself a notdocs project published this way: markdown files in a git repository, with `"visibility": "public"` in its `notdocs.config.json`.
