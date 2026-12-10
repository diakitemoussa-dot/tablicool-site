# TabliCool · New Design

Site interactif 3D (three.js) du nouveau design du TabliCool : explorer, démonter, remonter, cotes, fiche de présentation, visite guidée et AR (Android WebXR / iOS Quick Look).

- `index.html` : toute l'application
- `tablicool.glb` : modèle exporté de Blender (images clés à la frame 345, couvercle fermé)
- `vendor/` : three.js r0.187 et ses add-ons, en local (pas de CDN)

Test local : `node` + un petit serveur statique, puis ouvrir `http://localhost:<port>/`. L'AR demande https et un vrai téléphone.
Échelle réelle estimée : `REAL = 1/3.3` dans `index.html` (à confirmer).
