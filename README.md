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
Ouvrir l'URL (https obligatoire) dans le navigateur du Quest, entrer, puis « Réalité mixte (Quest) ». Le TabliCool se pose à 1 m devant le joueur, au sol, à taille réelle (100 %). Pas de rayon : on touche avec la main.
- **Menu magique** : ouvrir une main, paume vers le haut (ou tourner la manette paume en haut) : le menu surgit au-dessus de la paume avec des étincelles. On le choisit du bout de l'index de l'autre main. Il disparaît quand la main se referme. Trois onglets : Vue (animation, éclater, taille, replacer, mesures), Mesures, Pièce (fiche et actions).
- **Mains** : avatar translucide qui suit les doigts (suivi des mains à activer dans les réglages du Quest). Avec les manettes, une main virtuelle est posée sur la manette (gâchette = index, grip = autres doigts).
- **Toucher / saisir** : seulement quand la main est DANS la pièce. Bout de l'index dans une pièce = sélection ; pincer (mains) ou serrer grip/gâchette (manettes) dans la pièce = la saisir et la déplacer ; geste bref sur un tiroir = ouvrir/fermer. Pincer dans le vide ne fait rien. La taille ne change que par le menu (Taille −, 100 %, +).
- **Mesures** : bouton « Mesures » (onglet Vue ou Mesures) : Aucune, Pièce choisie, Principales (35 cm et plus), Toutes. Chaque pièce porte ses 3 cotes sur ses propres axes : L rouge (longueur), P bleu (profondeur), H vert (hauteur). Éclater le modèle rend « Toutes » plus lisible.
- Code : bloc « Meta Quest » de `index.html` (6 sections : état, panneau, mesures, main avatar, interaction, session). Test sans casque : `window.__tc.quest`.

### Quest : kora et rotation des pièces
- **Musique** : une boucle de kora (`yere_yere_kora.mp3`, extraite de la bande son de l'expérience Yere Yere) joue en fond pendant la réalité mixte, avec fondu à l'entrée et à la sortie. Le bouton « Kora : Oui/Non » du panneau (onglet Vue) la coupe ou la relance.
- **Rotation** : en tenant une pièce (dans la pièce, main pincée ou gâchette/prise), tourner la main fait tourner la pièce sur elle-même autour de son centre. Ses mesures tournent avec elle. « Tout remettre » / « Remonter » ramène l'orientation d'origine.
- **Menu de la paume** : il faut ouvrir la main bien à plat, paume vers le haut, devant soi et sous le regard, et la tenir presque 1 s (un anneau se resserre pendant la charge). Une main qui bouge, mi-ouverte ou au-dessus de la tête ne le déclenche pas.
- **Taille d'une pièce** : pincer la même pièce avec les deux mains et les écarter l'agrandit, les rapprocher la réduit (30 % à 300 %). Les boutons « Pièce − / 100 % / + » de l'onglet Pièce font la même chose. Les cotes affichées suivent la taille.
