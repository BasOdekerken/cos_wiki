# Curse of Strahd wiki

Our notes for the Curse of Strahd campaign, published with [Quartz](https://quartz.jzhao.xyz/). The notes themselves are in Dutch.

Site: https://basodekerken.github.io/cos_wiki

## Where things are

| Path | Contents |
| --- | --- |
| `content/` | All pages (open this folder as a vault in Obsidian) |
| `content/Media/` | Images and maps |
| `content/private/` | Personal notes; **not** published and not committed to git |
| `quartz.config.yaml` | Title, colours, fonts and plugins |
| `quartz/styles/custom.scss` | Custom styling |

The site also has a page showing which Obsidian features work: `content/Wiki/Wat werkt er.md`.

## Preview locally

```bash
npm install
npx quartz build --serve
```

The site then runs at http://localhost:8080.

## Publishing

```bash
npx quartz sync
```

This commits your changes, pulls everyone else's and pushes. Every push to `v5` triggers GitHub Actions, which builds the site and deploys it to GitHub Pages.
