# AI News Digest - Workflow n8n

> **Automatisation de veille informationnelle avec scraping, IA et envoi d'e-mail, sans une seule ligne de code.**

## Description

Ce workflow **n8n** scrape automatiquement les articles les plus populaires de [Hacker News](https://news.ycombinator.com/), les filtre, les soumet à un **agent IA** (via OpenRouter) qui rédige un e-mail de veille professionnel en HTML, puis l'envoie directement dans votre boîte Gmail.

Le tout tourne en autonomie complète selon un déclencheur planifié (ex : tous les matins à 08h00).

## Architecture du Workflow

```
[Schedule Trigger]
       ↓
[HTTP Request] - GET https://news.ycombinator.com/
       ↓
[HTML Extraction] - extractHtmlContent
       ↓
[Split Out] - 30 articles extraits
       ↓
[Limit] - Filtre les 5 premiers articles
       ↓
[AI Agent] - OpenRouter Chat Model (LLM)
       ↓
[Send a message] - Gmail
```

## Noeuds utilisés

| Noeud | Rôle |
|---|---|
| **Schedule Trigger** | Déclenche le workflow selon une planification (ex : quotidien à 08h00) |
| **HTTP Request** | Scrape la page HTML de Hacker News via une requête GET |
| **HTML** (`extractHtmlContent`) | Parse le HTML et extrait les titres et liens des articles |
| **Split Out** | Éclate le tableau d'articles en 30 items individuels |
| **Limit** | Réduit la liste aux **5 articles** les plus pertinents |
| **AI Agent** | Agent LangChain connecté à un LLM via OpenRouter pour générer l'e-mail |
| **OpenRouter Chat Model** | Modèle de langage utilisé par l'agent (configurable : GPT-4, Claude, etc.) |
| **Send a message** | Envoie l'e-mail HTML final via Gmail |

## Prompt de l'Agent IA

L'agent IA reçoit les 5 articles en JSON et utilise le prompt suivant pour générer l'e-mail :

```
Tu es un expert en veille informationnelle et en rédaction de newsletters.
Ton objectif est de générer un résumé de recherche pour les articles fournis
et de rédiger un e-mail prêt à être envoyé.

Voici les données des articles reçues en entrée (au format JSON) :
{{ $json.data }}

### Instructions de rédaction :
1. Analyse : Prends connaissance des articles fournis dans le JSON.
2. Structure de l'e-mail :
   - Objet : Trouve un objet d'e-mail percutant en lien avec les articles.
   - Salutation : Une salutation professionnelle (ex: "Bonjour,").
   - Introduction : Une courte phrase pour introduire le sujet de la veille.
   - Corps : Pour chaque article, un court paragraphe (2-3 phrases max)
     mettant en avant les points clés, suivi d'un lien si disponible.
   - Conclusion / Signature : Une formule de politesse standard.

### Contraintes de formatage :
- Formate le corps entièrement en HTML (<p>, <ul>, <li>, <strong>, <br>)
- Ne mets pas de balises Markdown (```html) - donne uniquement le HTML brut.
- Reste factuel, concis et adopte un ton professionnel.
```

## Mise en place

### Prérequis

- Une instance **n8n** (cloud ou self-hosted)
- Un compte **OpenRouter** avec une clé API
- Un compte **Gmail** connecté à n8n (via OAuth2)

### Étapes d'installation

1. **Importer le workflow** : copiez le JSON du workflow dans n8n via *Import from file* ou *Import from URL*.
2. **Configurer OpenRouter** : ajoutez vos credentials OpenRouter dans le noeud *OpenRouter Chat Model*.
3. **Configurer Gmail** : connectez votre compte Gmail via OAuth2 dans le noeud *Send a message* et renseignez l'adresse destinataire.
4. **Planifier le déclencheur** : dans le noeud *Schedule Trigger*, définissez la fréquence souhaitée (ex : chaque jour à 08h00).
5. **Activer le workflow** : cliquez sur *Active* pour lancer l'automatisation.

## Exemple de résultat

L'agent génère automatiquement un e-mail au format HTML similaire à celui-ci :

```html
<p>Bonjour,</p>
<p>Voici votre sélection d'actualités tech du jour :</p>
<ul>
  <li>
    <strong>Titre de l'article 1</strong><br>
    Résumé en 2-3 phrases...
    <a href="https://...">Lire l'article</a>
  </li>
  ...
</ul>
<p>Bonne lecture,<br>Votre assistant de veille IA</p>
```

## Personnalisation

- **Source d'actualités** : remplacez l'URL dans le noeud *HTTP Request* par n'importe quel site d'actualités (Product Hunt, Reddit, etc.)
- **Nombre d'articles** : modifiez la valeur du noeud *Limit* (actuellement : 5)
- **Modèle IA** : changez le modèle dans *OpenRouter Chat Model* (GPT-4o, Claude 3.5, Mistral, etc.)
- **Fréquence** : ajustez le *Schedule Trigger* selon vos besoins

## Structure du repository

```
.
├── README.md
└── workflow.json        # Export JSON du workflow n8n
```

## Licence

MIT - libre d'utilisation, de modification et de distribution.

*Construit avec [n8n](https://n8n.io/)*
