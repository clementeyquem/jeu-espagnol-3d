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
- **7 quêtes** à accomplir dans la ville (bouton 🎯 Quêtes)
- **⭐ Chasse aux étoiles** : 12 étoiles dorées cachées dans la ville
  (plaza, portes des bâtiments, pont, quartiers…) valent XP et pièces
- **🧠 Mini-jeu du mercado** : associe le mot espagnol au bon objet
  en 5 manches, avec correction douce et record sauvegardé
- **🎆 Feux d'artifice** à chaque montée de niveau
- **🔊 Ambiance sonore générée** dans le navigateur (WebAudio, aucun
  fichier) : arpèges doux, oiseaux le jour, grillons la nuit —
  désactivée par défaut, bouton en haut de l'écran
- **📸 Photo** : capture le village en PNG d'un toucher

## ⚙️ Fluidité

Le jeu vise d'abord le téléphone :

- **Qualité automatique** : un moniteur de FPS baisse ou remonte la
  résolution (pixelRatio plafonné), les ombres et certains effets si
  l'appareil rame ou au contraire tient facilement la cadence
- **Matériaux et géométries partagés** pour réduire les draw calls
- **Ombres sélectives** : seuls les objets assez grands projettent,
  carte d'ombres réduite sur mobile
- Aucun asset externe à charger : tout est généré par le code, seul
  three.js vient du CDN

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
- Le cycle jour/nuit dure environ 6 minutes et la météo change toute
  seule : ce sont des ambiances de jeu, pas une horloge réelle.
- Le son est **généré** (oscillateurs WebAudio), pas enregistré : il
  reste volontairement discret et peut varier selon le navigateur.
- Sur un téléphone très ancien, la qualité automatique peut passer en
  mode « éco » (résolution et ombres réduites) pour garder le jeu
  fluide.

## 🌱 Idées d'évolution

- Plus de quartiers, de bâtiments visitables et d'habitants
- Nouveaux dialogues et niveaux de difficulté (A1 → B1)
- Mini-jeu de lecture dans la bibliothèque (toucher les mots)
- Fête du village le soir, marché nocturne, train qui passe
- Version avec conversations libres branchée sur une API d'IA
  (clé personnelle de l'utilisateur)

## 📄 Licence

Projet personnel d'apprentissage, partagé pour être lu, joué et
amélioré. three.js est distribué sous licence MIT par ses auteurs.

## 🚀 Déploiement

La démo est publiée avec GitHub Pages depuis la branche `main`,
dossier racine `/ (root)` : chaque commit sur `main` relance
automatiquement le déploiement du site.
