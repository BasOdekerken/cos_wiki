---
title: Wat werkt er op de wiki?
tags:
  - wiki
---

Een overzicht van alles wat je in Obsidian kunt gebruiken en dat ook netjes op de site verschijnt. Bij elk onderdeel staat eerst het resultaat en daaronder (uitklapbaar) hoe je het schrijft.

> [!warning] Werkt níét op de site
> Community plugins met hun eigen code blocks, zoals **Fantasy Statblocks**, **Dice Roller**, **Initiative Tracker** en **Dataview**-queries. Die werken wel in Obsidian, maar op de site zie je alleen de ruwe tekst.

## Links

Link naar een pagina: [[Vix]]. Met andere tekst: [[Vix|onze druid]]. Naar een kopje: [[Vix#Uiterlijk]]. Een link naar een pagina die nog niet bestaat, zoals [[Strahd von Zarovich]], wordt vaag weergegeven.

Ga met je muis over een link om een preview te zien.

> [!example]- Zo schrijf je het
> ```markdown
> [[Vix]]
> [[Vix|onze druid]]
> [[Vix#Uiterlijk]]
> ```

## Embeds

Je kunt een (stukje van een) andere pagina in deze pagina tonen:

![[Vix#Uiterlijk]]

> [!example]- Zo schrijf je het
> ```markdown
> ![[Vix#Uiterlijk]]
> ```

## Afbeeldingen

Zet afbeeldingen in de map `Media` en gebruik de bestandsnaam. De afbeelding wordt zo breed als de tekst:

![[Vallaki.webp]]

> [!example]- Zo schrijf je het
> ```markdown
> ![[Vallaki.webp]]
> ![[Vallaki.webp|400]]
> ```
> Het getal achter de `|` is de breedte in pixels.

## Kaarten

Met de Obsidian plugin **TTRPG Tools: Maps** wordt een kaart interactief: inzoomen met het scrollwiel, slepen om te verschuiven. In Obsidian kun je er ook pins met links naar pagina's op zetten; die verschijnen dan ook op de site.

```zoommap
image: Media/Vallaki.webp
storage: note
id: vallaki
height: 500px
width: 100%
```

%%
ZOOMMAP-DATA id=vallaki
{
  "layers": [
    {
      "id": "default",
      "name": "Pins",
      "visible": true
    }
  ],
  "markers": [
    {
      "type": "pin",
      "id": "m1",
      "x": 0.680142406217546,
      "y": 0.38562923042555036,
      "layer": "default",
      "iconKey": "pin-red",
      "tooltip": "Hier hebben we mensen vermoord"
    }
  ],
  "size": {
    "w": 1170,
    "h": 720
  },
  "textLayers": []
}
/ZOOMMAP-DATA
%%

> [!example]- Zo schrijf je het
> ````markdown
> ```zoommap
> image: Media/Vallaki.webp
> storage: note
> id: vallaki
> height: 500px
> width: 100%
> ```
> ````
> Pins en lagen voeg je toe in Obsidian zelf (de plugin slaat ze onzichtbaar op in de pagina); de site laat ze alleen zien.

## Opmaak

Tekst kan **vet**, *cursief*, ~~doorgestreept~~ of ==gemarkeerd== zijn. %%Dit is een opmerking die niemand op de site ziet.%%

Een voetnoot werkt ook.[^1]

[^1]: Zoals deze, onderaan de pagina.

> [!example]- Zo schrijf je het
> ```markdown
> **vet**, *cursief*, ~~doorgestreept~~, ==gemarkeerd==
> %%Opmerking die alleen in Obsidian zichtbaar is%%
> Een voetnoot werkt ook.[^1]
>
> [^1]: Zoals deze, onderaan de pagina.
> ```

## Callouts

> [!info] Info
> Handig voor samenvattingen.

> [!tip] Tip
> Of voor advies aan de rest van de party.

> [!danger] Gevaar
> Vertrouw niemand in Barovia.

> [!question]- Ingeklapt (klik om te openen)
> Met een `-` achter het type is de callout standaard dicht.

> [!quote]
> *"Welcome to my home. Enter freely and of your own will."*

> [!example]- Zo schrijf je het
> ```markdown
> > [!info] Titel
> > Tekst in de callout.
>
> > [!question]- Ingeklapt
> > Met een min-teken is hij standaard dicht.
> ```
> Andere types: `note`, `abstract`, `todo`, `success`, `warning`, `failure`, `bug`, `example`, `quote`.

## Infobox

Het blok rechtsboven op [[Vix]] is een eigen callout-type voor de wiki. Begin een pagina met:

> [!example]- Zo schrijf je het
> ```markdown
> > [!infobox] Naam
> > ![[portret.png]]
> >
> > | Algemeen | |
> > | --- | --- |
> > | **Ras** | Human |
> > | **Class** | Fighter |
> ```

## Tabellen

| Item | Gevonden in | Wie heeft het |
| --- | --- | --- |
| Zilveren dolk | Death House | *nog niemand* |

> [!example]- Zo schrijf je het
> ```markdown
> | Item | Gevonden in | Wie heeft het |
> | --- | --- | --- |
> | Zilveren dolk | Death House | *nog niemand* |
> ```

## Tags

Tags zoals #wiki worden klikbaar en krijgen een eigen overzichtspagina. Je kunt ze in de tekst zetten of bovenaan in de properties.

## Mermaid-diagrammen

```mermaid
flowchart LR
    A[De herberg] -->|de klus| B((De mist))
    B --> C[Death House]
    C --> D{Wat nu?}
    D -->|oost| E[Village of Barovia]
    D -->|west| F[???]
```

> [!example]- Zo schrijf je het
> ````markdown
> ```mermaid
> flowchart LR
>     A[De herberg] -->|de klus| B((De mist))
>     B --> C[Death House]
> ```
> ````
> Zie [mermaid.js.org](https://mermaid.js.org) voor alle soorten diagrammen (stamboom, tijdlijn, enz.).
