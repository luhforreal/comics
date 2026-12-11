# PANEL — catalogue de comics

Une interface autonome et responsive de découverte de comics DC et Marvel. Ouvrir
`index.html` dans un navigateur pour essayer les filtres par univers, la recherche
(séries, auteurs et personnages), les thèmes, les fiches détaillées et les liens
vers les éditeurs.

## Couvertures et catalogue réel

Le projet n'embarque pas de fausses images de couverture. Les fiches de démonstration
utilisent une couverture typographique de remplacement; les vraies images, synopsis
et variantes doivent être fournies par un endpoint serveur ComicVine. ComicVine
requiert une clé API : ne l'ajoutez jamais dans `index.html` ou dans un autre code
accessible au navigateur. Le proxy doit aussi appliquer les conditions d'utilisation
de l'API et les politiques de cache appropriées.

Configurez l'URL de votre proxy en modifiant la configuration au début du script :

```js
window.PANEL_CONFIG = { comicCatalogEndpoint: "/api/comics" };
```

Le navigateur effectue un `GET` et attend une réponse JSON de cette forme :

```json
{
  "items": [
    {
      "id": "absolute-batman-1",
      "publisher": "DC",
      "category": "Absolute Universe",
      "series": "Absolute Batman",
      "issue": "1",
      "writer": "Scott Snyder",
      "artist": "Nick Dragotta",
      "date": "02 oct. 2024",
      "coverUrl": "https://…/cover.jpg",
      "sourceUrl": "https://…",
      "description": "Synopsis de l'issue.",
      "characters": ["Bruce Wayne", "Batman"],
      "previewUrl": "https://…",
      "variantCovers": [
        { "label": "Variant B", "coverUrl": "https://…/variant.jpg" }
      ]
    }
  ]
}
```

`publisher` vaut `Marvel` pour une entrée Marvel; toute autre valeur est traitée
comme DC. Les URLs des couvertures doivent provenir de sources autorisées et être
accessibles depuis le navigateur (CORS). En l'absence de proxy configuré, le
catalogue intégré reste disponible et les liens officiels s'ouvrent depuis les fiches.
