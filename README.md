# 🇪🇸 Jeu d'espagnol 3D — Pueblo

Un petit jeu web en 3D pour apprendre l'espagnol en explorant une ville :
promène-toi dans les rues et les quartiers, entre dans les bâtiments,
parle aux habitants, accomplis des quêtes et gagne de l'XP.

## 🎮 Démo jouable

La démo est hébergée avec GitHub Pages :

**https://clementeyquem.github.io/jeu-espagnol-3d/**

Elle fonctionne sur téléphone et sur ordinateur, directement dans le
navigateur, sans installation.

## 🗺️ La ville

- **Plaza Mayor** avec sa fontaine, point de départ de l'aventure
- **Café Sol** ☕ — commande un café à Lucía
- **Biblioteca** 📚 — demande un livre à Sofía
- **Cine Luna** 🎬 — choisis un film avec Diego
- **Mercado** 🍎 — achète des fruits à Carmen
- **Panadería** 🥐 — demande du pain et des churros à Paco
- **Iglesia** ⛪ — intérieur calme à visiter
- Plusieurs quartiers de maisons, des étals de marché, une rivière
  traversée par un pont, des collines et des nuages

### 🗺️ Map agrandie : les nouveaux quartiers

La ville fait maintenant environ **252 × 252 unités** (contre 176 × 176),
reliée par de nouvelles avenues au nord, à l'est, à l'ouest et au sud
du pont :

- **🚂 La gare (nord-ouest)** — bâtiment visitable avec guichet,
  horloge et panneau des départs ; **Andrés**, le chef de gare, te
  vend un billet en espagnol. Voie ferrée et train à quai dehors
- **🌳 Parque del Sol (ouest)** — jardins, étang, chemins croisés,
  parterres de fleurs et bancs
- **🔭 Le mirador (nord-est)** — terrasse avec longue-vue et vue sur
  toute la ville
- **⛵ Le port (sud, après le pont)** — quai, embarcadère, barques
  amarrées, terrasse, et le **Restaurante La Brasa** 🥘, visitable :
  **Rosa** y sert sa paella (panneau des prix à l'intérieur)
- **🫒 L'oliveraie (sud-ouest)** — rangées d'oliviers et champs
- De nouvelles maisons le long des avenues extérieures, lampadaires,
  panneaux de direction en espagnol (*Centro*, *Puerto*…) et une
  mini-carte à la nouvelle échelle
- **Une ville vivante** : cycle jour/nuit doux (aube, midi, soir doré,
  nuit étoilée avec lune), fenêtres et lampadaires qui s'allument le
  soir, ciel dégradé, météo changeante (soleil, nuages, petite pluie),
  oiseaux, papillons, fanions de fête, drapeau espagnol qui ondule,
  fontaine avec gouttelettes, reflets animés sur la rivière, bancs,
  parterres de fleurs, pins et orangers, et un bateau, *La Sirena*,
  qui traverse la rivière en baissant sa voile sous le pont
- Les habitants ont des **routines** (Mateo et Elena se promènent de
  point en point) et des **bulles de phrases espagnoles** ambiantes

Chaque bâtiment principal se visite : approche la porte, touche
**Entrer**, explore l'intérieur, parle à l'habitant, puis ressors par
la même porte.

## 🕹️ Contrôles

| Action | Téléphone | Ordinateur |
| --- | --- | --- |
| Marcher | Joystick virtuel | `ZQSD` / `WASD` / flèches |
| Courir | Joystick poussé à fond | `Maj` + déplacement |
| Pivoter la caméra | Glisser sur l'écran | Glisser à la souris |
| Zoomer | Pincement | Molette |
| Entrer / sortir, parler | Bouton d'action à l'écran | Bouton d'action à l'écran |
| Mini-jeu vocabulaire | Bouton 🧠 dans le mercado | Bouton 🧠 dans le mercado |
| Ambiance sonore | Bouton 🔊 / 🔇 en haut | Bouton 🔊 / 🔇 en haut |
| Photo du village | Bouton 📸 en haut | Bouton 📸 en haut |

## 💬 Apprendre en jouant

- Dialogues entièrement en espagnol avec **choix de réponses**
- **Correction douce en français** quand une réponse ne convient pas :
  on explique pourquoi, et on peut réessayer sans pénalité
- Indices de vocabulaire sous chaque réplique
- **XP, niveaux et pièces** sauvegardés automatiquement
- **9 quêtes** à accomplir dans la ville (bouton 🎯 Quêtes), dont
  le déjeuner au port et le billet de train
- **⭐ Chasse aux étoiles** : 18 étoiles dorées cachées dans la ville
  (plaza, portes des bâtiments, pont, quartiers, mirador, gare, parc,
  port, oliveraie…) valent XP et pièces. Les étoiles déjà trouvées
  dans une partie existante restent trouvées
- **🧠 Mini-jeu du mercado** : associe le mot espagnol au bon objet
  en 5 manches, avec correction douce et record sauvegardé
- **🎆 Feux d'artifice** à chaque montée de niveau
- **🔊 Ambiance sonore spatiale générée** dans le navigateur
  (WebAudio, aucun fichier) : la fontaine, le mercado, les cloches
  de l'église, le port et la gare s'entendent depuis leur vraie direction et s'éloignent
  quand on s'en écarte, plus arpèges doux, oiseaux le jour et
  grillons la nuit — désactivée par défaut, bouton en haut de l'écran
- **⚽ Ballons à pousser** sur la plaza, près du mercado, au parc,
  au mirador et au port : ils roulent, rebondissent sur les murs et
  s'arrêtent en douceur
- **📸 Photo** : capture le village en PNG d'un toucher

## ✨ Pack qualité

Le rendu utilise les plugins officiels de three.js `0.160.0`
(addons chargés depuis le même CDN, versions épinglées) :

- **Post-processing** : bloom lumineux sur les lampadaires, fenêtres
  et étoiles (surtout la nuit), antialiasing FXAA et sortie couleur
  cinéma (ACES) — via `EffectComposer`, `UnrealBloomPass`,
  `FXAAShader` et `OutputPass`
- **Environnement lumineux** : `RoomEnvironment` + PMREM pour des
  reflets doux sur la rivière, la fontaine et les vitres, eau en
  matériau physique réfléchissant, ombres douces
- **Détails procéduraux** : textures générées par le code (herbe,
  pavés de la plaza, asphalte), encadrements et volets aux fenêtres,
  jardinières, corniches, lanternes de porte, branches d'arbres,
  personnages avec chaussures, ceinture et tête animée — aucun
  modèle externe à télécharger
- **Physique légère maison** : collisions cercle/murs avec glissement
  propre dans les coins, déplacement en sous-pas, ballons poussables
  avec friction et rebonds (pas de moteur physique lourd, pour
  garder le jeu fluide sur téléphone)
- **Animations lissées** : caméra, zoom, joystick et accélération
  amortis (damping), plus d'à-coups

## ⚙️ Fluidité

Le jeu vise d'abord le téléphone :

- **Qualité automatique** en 3 niveaux, affichée en haut de l'écran :
  « éco » (rendu direct, résolution et ombres réduites),
  « équilibrée » (antialiasing FXAA), « haute » (bloom + FXAA).
  Un moniteur de FPS monte ou descend de niveau tout seul selon la
  cadence réelle de l'appareil, téléphone compris
- Si le post-processing échoue sur un navigateur, le jeu repasse
  automatiquement en rendu direct : jamais d'écran noir
- **Matériaux et géométries partagés** pour réduire les draw calls ;
  les arbres des nouveaux quartiers sont en **instances**
  (`InstancedMesh`) et les maisons extérieures en version simplifiée,
  pour que la map agrandie ne multiplie pas les objets dessinés
- **Brouillard de distance** et carte d'ombres qui suit le joueur :
  seules les ombres proches sont calculées finement
- **Ombres sélectives** : seuls les objets assez grands projettent,
  carte d'ombres réduite sur mobile
- Aucun asset externe à charger : tout est généré par le code, seuls
  three.js et ses addons viennent du CDN

## ▶️ Lancer en local

Aucune compilation n'est nécessaire : le jeu est un seul fichier
`index.html` qui charge [three.js](https://threejs.org/) depuis un CDN.

```bash
# Option 1 : serveur local simple
python3 -m http.server 8000
# puis ouvrir http://localhost:8000

# Option 2 : npx
npx serve .
```

> Ouvrir le fichier directement (`file://`) peut fonctionner, mais un
> petit serveur local est recommandé pour éviter les restrictions du
> navigateur sur les modules JavaScript.

## 📁 Structure

```
.
├── index.html   # Le jeu complet : scène 3D, ville, intérieurs,
│                # dialogues, quêtes, interface (HTML + CSS + JS)
├── README.md    # Ce fichier
└── .gitignore
```

Le jeu utilise [three.js](https://threejs.org/) `0.160.0`, chargé via
un import map depuis le CDN jsDelivr. Tout le reste (modèles 3D,
personnages, enseignes, dialogues) est généré par le code : aucun
asset externe, aucune image à télécharger.

## ⚠️ Limites honnêtes de cette démo publique

- **Dialogues scriptés** : dans cette version publique, les habitants
  suivent des conversations écrites à l'avance avec des choix de
  réponses. Il n'y a **pas d'IA côté serveur** : tu ne peux pas écrire
  librement tes phrases, et les personnages ne retiennent pas tes
  conversations d'une visite à l'autre.
- **Progression locale** : XP, quêtes et pièces sont sauvegardés dans
  le `localStorage` de ton navigateur. Changer de navigateur ou
  effacer les données du site réinitialise la partie. Aucun compte,
  aucun serveur, aucune donnée personnelle collectée.
- **Connexion requise au premier chargement** pour récupérer three.js
  depuis le CDN.
- Les intérieurs sont volontairement simples et stylisés : c'est un
  prototype jouable, pas un jeu commercial.
- La map agrandie reste un monde **plat** : le mirador est une
  terrasse au sol, pas une vraie colline à gravir, et le train est à
  quai sans circuler pour l'instant.
- Le cycle jour/nuit dure environ 6 minutes et la météo change toute
  seule : ce sont des ambiances de jeu, pas une horloge réelle.
- Le son est **généré** (oscillateurs WebAudio), pas enregistré : il
  reste volontairement discret et peut varier selon le navigateur.
- Sur un téléphone très ancien, la qualité automatique peut passer en
  mode « éco » (résolution et ombres réduites, effets lumineux
  coupés) pour garder le jeu fluide : le bloom n'apparaît qu'au
  niveau « haute », atteint seulement si l'appareil tient la cadence.
- L'audio spatial dépend du navigateur (PannerNode HRTF) : sur
  certains appareils, l'effet de direction peut être discret.

## 🌱 Idées d'évolution

- Nouveaux dialogues et niveaux de difficulté (A1 → B1)
- Mini-jeu de lecture dans la bibliothèque (toucher les mots)
- Fête du village le soir, marché nocturne, train qui circule
  vraiment entre la gare et la côte
- Version avec conversations libres branchée sur une API d'IA
  (clé personnelle de l'utilisateur)

## 📄 Licence

Projet personnel d'apprentissage, partagé pour être lu, joué et
amélioré. three.js est distribué sous licence MIT par ses auteurs.

## 🚀 Déploiement

La démo est publiée avec GitHub Pages depuis la branche `main`,
dossier racine `/ (root)` : chaque commit sur `main` relance
automatiquement le déploiement du site.
