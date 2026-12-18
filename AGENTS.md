# Règles du dépôt — WarLike Radio

## Ce dépôt

Un lecteur radio et une grille de programmation dans le navigateur, avec un catalogue de stations publiques, une régie (`control.html`), une page d'écoute (`public.html`) et la copie de WarLike Music sous `music/`. Le lecteur lit des flux chez leurs diffuseurs : il n'héberge, ne réémet ni n'enregistre rien.

## Avant de proposer un changement

```sh
npm test
node tests/smoke.mjs
node tests/browser-smoke.mjs     # site servi sur le port 8765, Playwright installé
```

## Interdit ici

- Réémettre, transcoder, enregistrer ou mettre en cache un flux d'un diffuseur ; ajouter au catalogue une station sans source publique citée dans le README. Une adresse publiée n'est pas une licence de rediffusion (WL-REPO-004).
- Fournir de la musique protégée ou un flux préchargé ; présenter la diffusion en direct vers plusieurs auditeurs comme disponible tant que le backend ne l'est pas (WL-HONEST-001).
- Envoyer à un serveur les fichiers audio de l'utilisateur : ils restent en mémoire de session (ou dans IndexedDB pour `music/`).
- Accepter un flux qui n'est pas en HTTPS.
- Modifier `music/index.html` sans relancer `npm test` : son script est autorisé par son empreinte dans `_headers`, qu'il faut alors mettre à jour. Modifier `music/runtime/base.js` sans mettre à jour `baseline.sha256`.
- Effacer les favoris, l'historique, les flux ajoutés ou la programmation enregistrés dans le navigateur (WL-DATA-001).
- Un `onclick="…"`, un nouveau script écrit dans une page ou une ressource d'un autre site (WL-WEB-004).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, appliquer une migration ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
