# SNMGB2026-2028

Espace personnel d'organisation pour une préparation CPGE B/L.

## Utilisation locale
1. Décompresser l'archive.
2. Ouvrir `index.html` dans un navigateur récent (Chrome, Firefox, Edge ou Safari).
3. Les données sont sauvegardées dans le stockage local de ce navigateur.

Pour activer l'installation PWA et le mode hors connexion, il faut servir le dossier via HTTPS ou localhost (par exemple avec un petit serveur local). L'ouverture directe de `index.html` fonctionne pour les fonctions principales, mais les service workers ne fonctionnent pas en `file://`.

## Mise en ligne
Le dossier peut être publié sur un hébergeur de site statique (par exemple GitHub Pages, Netlify ou Cloudflare Pages). Déployer le contenu du dossier à la racine du site.

## Important : stockage
Cette version ne possède pas encore de compte utilisateur ni de base de données en ligne. Les données sont stockées dans le navigateur et sur l'appareil où elles ont été saisies. Elles ne se synchronisent pas automatiquement entre appareils. Utiliser « Exporter mes données » pour créer une sauvegarde JSON, puis « Importer une sauvegarde » sur un autre appareil.

## Fichiers
- `index.html` : interface
- `styles.css` : design responsive
- `app.js` : fonctionnalités et stockage local
- `manifest.webmanifest` et `sw.js` : installation PWA et cache hors connexion sur hébergement compatible
- `icon.svg` : icône


## Veille & ouverture culturelle
Le menu comporte désormais un espace de veille trilingue (français, allemand, anglais) :
- accès direct aux sites de presse et aux podcasts / vidéos de référence ;
- vocabulaire avancé C1 en contexte ;
- parcours de lecture de 5, 15 ou 30 minutes ;
- carnet personnel de veille, enregistré dans le navigateur et inclus dans l'export JSON.

Les médias actualisent leurs propres pages. Cette version ne collecte pas automatiquement les titres de la semaine : une intégration de flux/API et une mise en ligne avec un service de récupération seraient nécessaires pour une véritable agrégation automatique.
