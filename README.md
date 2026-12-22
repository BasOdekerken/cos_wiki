# Curse of Strahd wiki

Onze aantekeningen voor de Curse of Strahd-campagne, gepubliceerd met [Quartz](https://quartz.jzhao.xyz/).

Site: https://basodekerken.github.io/cos_wiki

## Waar staat wat

| Map | Inhoud |
| --- | --- |
| `content/` | Alle pagina's (open deze map als vault in Obsidian) |
| `content/Media/` | Afbeeldingen en kaarten |
| `content/private/` | Eigen aantekeningen; wordt **niet** gepubliceerd en niet in git gezet |
| `quartz.config.yaml` | Titel, kleuren, lettertypes en plugins |
| `quartz/styles/custom.scss` | Eigen styling |

Op de site staat ook een pagina met voorbeelden van wat er werkt: `content/Wiki/Wat werkt er.md`.

## Lokaal bekijken

```bash
npm install
npx quartz build --serve
```

Daarna draait de site op http://localhost:8080.

## Publiceren

```bash
npx quartz sync
```

Bij elke push naar `v5` bouwt GitHub Actions de site en zet hem op GitHub Pages.
