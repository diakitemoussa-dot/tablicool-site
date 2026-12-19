# TabliCool · New Design

Site interactif 3D (three.js) du nouveau design du TabliCool : explorer, démonter, remonter, cotes, fiche de présentation, visite guidée et AR (Android WebXR / Scene Viewer, iOS moteur 8th Wall puis Quick Look), avec animation « couvercle puis éclatement ».

- `index.html` : toute l'application
- `tablicool.glb` : modèle exporté de Blender (images clés à la frame 345, couvercle fermé)
- `vendor/` : three.js r0.187 et ses add-ons, en local (pas de CDN)

Test local : `node` + un petit serveur statique, puis ouvrir `http://localhost:<port>/`. L'AR demande https et un vrai téléphone.
Échelle réelle estimée : `REAL = 1/3.3` dans `index.html` (à confirmer).
- `tablicool_ar.glb` / `tablicool2_ar.glb` : fichiers AR avec l'animation `Demonter` écrite dans le glb (Scene Viewer). À régénérer si le modèle change.
- iOS : le moteur 8th Wall (binaire `@8thwall/engine-binary@1.0.0`) est chargé depuis jsDelivr au premier usage (seule exception au « pas de CDN »).


## Meta Quest 3 : réalité mixte (passthrough)
Ouvrir l'URL (https obligatoire) dans le navigateur du Quest, entrer, puis « Réalité mixte (Quest) ». Le TabliCool se pose à 1 m devant le joueur, au sol, à taille réelle. Pas de rayon laser : on touche avec la main.
- Une main avatar translucide suit les doigts (suivi des mains, à activer dans les réglages du Quest). Avec les manettes, une main virtuelle est posée sur la manette : gâchette = l'index se replie, grip = les autres doigts.
- Effleurer une pièce du bout de l'index : elle est sélectionnée (fiche sur le panneau). L'approcher : elle s'illumine et son nom apparaît.
- Pincer (mains) ou serrer grip/gâchette (manettes) près d'une pièce : la saisir et la déplacer ; geste bref sur un tiroir : ouvrir/fermer.
- Deux mains qui serrent dans le vide : taille + rotation.
- Panneau flottant (à gauche, à portée de main) : toucher un bouton du bout de l'index.
- Code : bloc « Meta Quest » dans `index.html` (`startQuest`, `qUpdate`...). Test sans casque : `window.__tc.quest`.
