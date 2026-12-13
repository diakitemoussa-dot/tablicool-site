# TabliCool · New Design

Site interactif 3D (three.js) du nouveau design du TabliCool : explorer, démonter, remonter, cotes, fiche de présentation, visite guidée et AR (Android WebXR / Scene Viewer, iOS moteur 8th Wall puis Quick Look), avec animation « couvercle puis éclatement ».

- `index.html` : toute l'application
- `tablicool.glb` : modèle exporté de Blender (images clés à la frame 345, couvercle fermé)
- `vendor/` : three.js r0.187 et ses add-ons, en local (pas de CDN)

Test local : `node` + un petit serveur statique, puis ouvrir `http://localhost:<port>/`. L'AR demande https et un vrai téléphone.
Échelle réelle estimée : `REAL = 1/3.3` dans `index.html` (à confirmer).
- `tablicool_ar.glb` / `tablicool2_ar.glb` : fichiers AR avec l'animation `Demonter` écrite dans le glb (Scene Viewer). À régénérer si le modèle change.
- iOS : le moteur 8th Wall (binaire `@8thwall/engine-binary@1.0.0`) est chargé depuis jsDelivr au premier usage (seule exception au « pas de CDN »).

