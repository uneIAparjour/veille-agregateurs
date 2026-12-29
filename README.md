# Veille agrégateurs — uneiaparjour.fr

Outil de veille quotidienne pour [uneiaparjour.fr](https://www.uneiaparjour.fr). Agrège les nouveaux outils IA publiés sur une trentaine de répertoires sources, génère un fichier `tools.json` mis à jour chaque soir, et expose une interface de triage via GitHub Pages.

**Interface** → [uneiaparjour.github.io/veille-agregateurs](https://uneiaparjour.github.io/veille-agregateurs)

---

## Fonctionnement

```
GitHub Actions (une fois par jour, avant la veille de 20h)
    ↓
fetch_tools.py
    ↓ interroge ~39 sources (RSS, WP API, JSON API, scraping HTML)
classify.py  ← classe chaque entrée (outil/article/expert, prix, verdict)
tools.json  ←  commit automatique si changement
    ↓
index.html  ←  lit tools.json via fetch(), affiche les cartes
```

Le script Python tourne côté serveur (GitHub Actions), sans contrainte de CORS ni de restriction IP. L'interface HTML est statique et ne fait qu'une seule requête : lire `tools.json`.

---

## Structure du dépôt

```
📄 index.html              ← Interface GitHub Pages (lecture tools.json)
📄 fetch_tools.py          ← Script de collecte
📄 classify.py             ← Tri : article / expert / prix / verdict (retenu, à vérifier, écarté)
📄 tools.json              ← Données générées automatiquement
📄 README.md               ← Ce fichier
📁 .github/workflows/
    fetch-tools.yml        ← Déclenchement quotidien + manuel
```

---

## Sources (39)

Les sources sont classées par stratégie d'accès. Certaines sont bloquées par Cloudflare depuis les IPs GitHub Actions et retournent 0 résultats — elles sont conservées car les IPs peuvent changer.

### Sources fiables (RSS / API officielle)

| Source | Méthode |
|--------|---------|
| Product Hunt AI | RSS officiel — URL réelle extraite du HTML de la description |
| Hacker News | API Algolia `tags=show_hn` — filtrée sur titres IA |
| BetaList | RSS public — filtrée sur contenu IA |
| GitHub Topics AI | Atom feed public `topics/artificial-intelligence` |
| Reddit r/aitools | JSON API public — liens externes uniquement |
| The Rundown AI | RSS newsletter — liens outils extraits du contenu |

### Répertoires — WP REST API

| Source | URL |
|--------|-----|
| Aixploria | aixploria.com |
| aiapp.fr | aiapp.fr |
| iaweb.fr | iaweb.fr |
| WikiAI Tools | wikiaitools.com |
| Best of AI | bestofai.com |
| Notable AI | noteableai.com |
| AI Tool Guru | aitoolguru.com |
| Best Free AI | bestfreeaiwebsites.com |
| HD Robots | hdrobots.com |
| Tools Story | toolsstory.net |
| Mad Genius | madgenius.co |
| AI Tools LOL | aitools.lol |
| AI Finder | ai-finder.net |
| AI Tool Hunt | aitoolhunt.com |
| AI Tool Board | aitoolboard.com |
| Fastpedia | fastpedia.io |

### Répertoires — API JSON / Next.js

| Source | URL |
|--------|-----|
| There's an AI for That | theresanaiforthat.com |
| Futurepedia | futurepedia.io |
| OpenFuture AI | openfuture.ai/fr |
| AI Tool Net | aitoolnet.com |
| dang.ai | dang.ai |
| AI Tools FYI | aitools.fyi |
| AI Scout | aiscout.net |
| AI Library | ailibrary.io |
| AI Center | aicenter.ai |
| ToolScout | toolscout.ai |
| Toolspedia | toolspedia.io |
| Faind.ai | faind.ai |

### Répertoires — scraping HTML

| Source | URL |
|--------|-----|
| AI Top Tools | aitoptools.com/free-ai-tools/ |
| AI Secret (DAILY TL;DR) | aisecret.us |
| AI of the Day | aioftheday.com |

### Sources bloquées Cloudflare (0 résultats depuis GitHub Actions)

futuretools.io · powerfulai.tools · toolify.ai · aitoolsdirectory.com · aitools.sh

---

## Format de tools.json

```json
{
  "generated_at": "2026-04-22T18:00:00+00:00",
  "count": 87,
  "tools": [
    {
      "name": "Nom de l'outil",
      "tool_url": "https://site-de-loutil.com",
      "description": "Description courte.",
      "source": "Nom du répertoire source",
      "date_iso": "2026-04-22T10:30:00+00:00",
      "categories": ["images", "texte"]
    }
  ]
}
```

Les catégories sont assignées automatiquement par correspondance de mots-clés sur le nom et la description. Elles correspondent aux 32 catégories WordPress du site.

---

## Interface

`index.html` charge `tools.json` et affiche les outils sous forme de cartes. Chaque carte propose trois actions dont l'état est persisté dans `localStorage`, sans expiration — un outil non trié reste visible tant qu'il n'a pas été traité, même des semaines après sa première apparition :

- **À publier** — l'outil est ajouté à la sélection du jour
- **Déjà publié** — masqué dans le filtre "Non traités"
- **Ignorer** — écarté jusqu'à réinitialisation

`tools.json` lui-même est cumulatif : chaque run fusionne les nouveaux résultats avec le fichier existant au lieu de l'écraser, pour qu'un outil non trié ne disparaisse jamais simplement parce qu'il est sorti de la fenêtre « récent » d'une source (RSS/API qui ne gardent que les derniers items).

Un bouton **Exporter la sélection** génère un bloc texte copier-coller pour amorcer la rédaction d'un article (nom, URL, description, catégories suggérées, source).

---

## Déclenchement

Le workflow `fetch-tools.yml` s'exécute :
- **Automatiquement** chaque jour — `cron: '17 8 * * *'` (9h17 à Paris l'hiver, 10h17 l'été). GitHub lance souvent les runs planifiés avec plusieurs heures de retard : l'heure réelle varie
- **Manuellement** depuis l'onglet Actions → Run workflow

Le commit n'est effectué que si `tools.json` a changé (`git diff --quiet`).

---

## Dépendances Python

```
requests
feedparser
beautifulsoup4
lxml
```

Installées automatiquement par le workflow via `pip install`.

---

## Licence

**Code** (`fetch_tools.py`, `index.html`) — [MIT License](https://opensource.org/licenses/MIT)

Copyright (c) 2026 Bertrand Formet — uneiaparjour.fr

Permission is hereby granted, free of charge, to any person obtaining a copy of this software to deal in the Software without restriction, including the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, subject to the condition that the above copyright notice is included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

---

**Données** (`tools.json`) — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Librement réutilisables et adaptables, y compris à des fins commerciales, avec mention de la source : **Bertrand Formet — uneiaparjour.fr**. Les contenus originaux des répertoires sources restent soumis à leurs propres droits.


---

## Tri automatique (classify.py)

Chaque entrée reçoit un **verdict** et la liste des **raisons** (affichées sur la carte) :

| Verdict | Sens |
|---|---|
| `keep` Retenu | outil grand public, free ou freemium confirmé |
| `review` À vérifier | le filtre ne sait pas : prix inconnu, description vide, titre en phrase, mot « API », source mixte (Product Hunt, Hacker News), lien vers l'annuaire |
| `drop` Écarté | article (levée de fonds, actualité, listicle, tutoriel), trop technique (MCP, SDK, CLI, Docker, lien GitHub…), payant confirmé, contenu adulte |

Rien n'est supprimé : les écartés restent consultables (puce « Écartés »). Les règles se corrigent dans `classify.py` (mots-clés « forts » = tranchent ; « faibles » = renvoient en « à vérifier »), puis `python3 classify.py tools.json --write` reclasse tout le stock.

Les sources mortes (404, 403 Cloudflare, 521) sont dans `DORMANT_WP_DIRECTORIES` et ne sont retestées que le 1er du mois.
