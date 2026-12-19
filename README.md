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
Ouvrir l'URL (https obligatoire) dans le navigateur du Quest, entrer, puis « Réalité mixte (Quest) ». Le TabliCool se pose à 1,6 m devant le joueur, au sol, à taille réelle.
- Rayon + gâchette (ou pincement des mains) sur une pièce : clic = sélection / ouvre un tiroir ; maintenu = attraper et déplacer (joystick avant/arrière = éloigner/rapprocher).
- Grip : déplacer le TabliCool ; deux grips : taille + rotation.
- Mains nues (suivi des mains à activer dans les réglages du Quest) : le panneau indique « Mains détectées », les articulations s'affichent. Pincer (pouce + index) une pièce la saisit, elle suit la main ; pincement rapide sur un tiroir = ouvrir/fermer ; deux mains qui pincent dans le vide = taille + rotation ; toucher un bouton du panneau du bout de l'index l'active.
- Panneau flottant : animation, éclater/remonter, tout remettre, taille, replacer, infos et actions de la pièce visée.
- Code : bloc « Meta Quest » dans `index.html` (fonctions `startQuest`, `qUpdate`...). Test sans casque : `window.__tc.quest`.
