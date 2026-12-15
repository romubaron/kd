# Site de Klervi Dalibot

Portfolio de Klervi Dalibot (journaliste, rédactrice, présentatrice). Site statique : `index.html` + `style.css`, aucun build, aucune dépendance.
Développé par Gravity (voir `gravity.yaml`) : une issue = une tâche, avec les sections Goal / Acceptance criteria / Dependencies.

## Règles
- HTML/CSS natif. Pas de framework, pas de npm. JS seulement si le HTML/CSS ne suffit pas, inline et court.
- Texte du site en français. Garder `lang="fr"` et un `<title>` sur chaque page.
- Couleurs via les variables de `:root` dans `style.css` (le mode sombre les redéfinit).
- Mobile d'abord : rien ne doit déborder horizontalement à 360px de large.
- Images dans `images/`, compressées, avec un `alt` descriptif.
- Les cartes « Article » entre `<!-- articles:début … -->` et `<!-- articles:fin -->` sont regénérées par `articles.py` à chaque mise en ligne et chaque jour : ne pas les éditer à la main, garder les deux marqueurs, et changer le gabarit d'une carte article dans `articles.py` (fonction `render`).
- Ne pas inventer de faits sur Klervi : chaque info doit venir d'une source (France 3, Ginkio) ou de l'issue.

## Vérifier
`python3 check.py` : `lang` et `<title>`, un seul `<h1>` sans saut de niveau de titre, `alt`/`width`/`height` sur chaque `<img>`, `rel="noopener"` sur les liens `target="_blank"`, liens et ancres locaux, et marqueurs d'articles utilisables par `articles.py`. C'est la commande que Gravity et la CI lancent.
Aperçu local : `python3 -m http.server` puis http://localhost:8000.
