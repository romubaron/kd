# Ajouter des médias aux cartes

Le site n'embarque aucun média fictif ni photo de stock : une photo ou une vidéo n'apparaît que si elle existe réellement et si Klervi (ou le diffuseur) en autorise la publication.
Tout reste utilisable sans JS (liens externes, image en grand format) ; le JS inline de `index.html` ajoute les lecteurs et la visionneuse. Rien de tiers n'est chargé avant le clic du visiteur.

## Vidéos individuelles

Ajouter `data-embed` au lien existant dans la carte, sans retirer le lien externe :

```html
<a href="https://www.youtube.com/watch?v=XXXXXXXXXXX" data-embed target="_blank" rel="noopener">Voir le replay</a>
```

Un bouton « Lire ici » apparaît à côté du lien et ouvre un lecteur 16:9 modal (plein écran possible, fermeture par bouton ou Échap, la lecture s'arrête à la fermeture).

| Source | URL acceptée | Lecteur |
| --- | --- | --- |
| YouTube | `watch?v=`, `live/`, `youtu.be/` | `youtube-nocookie.com` (mode confidentialité renforcée) |
| Vimeo | `https://vimeo.com/123456789` ou `.../123456789/clé` (vidéo individuelle) | `player.vimeo.com`, `dnt=1` |
| Fichier | `.mp4` / `.webm` du dépôt (ex. `videos/…`) | `<video controls>` natif |

- Les liens de médiathèque, de dossier ou de « review » Vimeo (Assises de l'économie de la mer 2025, médiathèque des Assises de la pêche 2026) ne sont **pas** intégrables : ils restent des liens externes, sans `data-embed` (et le JS ignore de toute façon les URL non reconnues). Pour les Assises de la mer, il faut obtenir les URL individuelles de chaque vidéo, avec intégration autorisée.
- Si le diffuseur interdit l'intégration, ne pas la contourner : retirer `data-embed` et garder le lien externe.
- Vérifier avant d'ajouter `data-embed` : `curl -s -o /dev/null -w '%{http_code}' "https://www.youtube.com/oembed?format=json&url=<URL encodée>"` répond `200` si l'intégration est autorisée, `401` si le diffuseur l'interdit.
- Vérifié le 7 décembre 2026 : les 11 vidéos YouTube de `index.html` répondent `200` (intégration autorisée).
- Fichiers vidéo : MP4 H.264/AAC (WebM en option), 720p, quelques dizaines de Mo au plus. La visionneuse n'ajoute pas de `<track>` : indiquer dans la carte si des sous-titres existent ailleurs.

## Galeries photo (scène, backstage, interviews)

Déposer les fichiers dans `images/` : une miniature (~480 × 360 px) et un grand format (~1600 px de large), en JPEG ou WebP compressés (< 300 Ko pour le grand format). Le `alt` décrit la scène ; `width`/`height` sont ceux de la miniature (`check.py` l'exige). Légende (`data-caption`) et crédit (`data-credit`) sont facultatifs, mais le crédit est à renseigner si le photographe l'exige. Vérifier les droits à l'image des personnes et du photographe avant publication.

Exemple (non publié) à placer dans une carte, après les liens :

```html
<ul class="gallery" aria-label="Photos de l'événement">
  <li><a href="images/exemple-scene.jpg" data-caption="Table ronde sur scène" data-credit="Nom du photographe">
    <img src="images/exemple-scene-vignette.jpg" width="480" height="360" alt="Klervi Dalibot animant une table ronde devant quatre intervenants" loading="lazy" decoding="async"></a></li>
  <li><a href="images/exemple-backstage.jpg" data-caption="En coulisses">
    <img src="images/exemple-backstage-vignette.jpg" width="480" height="360" alt="Préparation en coulisses avant l'émission" loading="lazy" decoding="async"></a></li>
</ul>
```

Plusieurs photos : boutons Précédente/Suivante et flèches du clavier dans la boîte de dialogue. N'ajouter une galerie que si ses fichiers existent (jamais de vignette cassée ni de carte vide).

## Cartes d'articles

Les cartes entre `articles:début` et `articles:fin` sont générées par `articles.py` : n'y ajouter aucun média.
