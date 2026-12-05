# Érosion hydraulique et thermique en temps réel sur GPU

Simulateur interactif d'érosion de terrain en C++ et OpenGL 4.3, entièrement calculé sur la carte graphique avec des compute shaders. Projet de **TER** (Travail d'Étude et de Recherche) du Master IMAGINE, Université de Montpellier, 2025-2026, encadré par Nicolas Lutz.

Le moteur implémente le modèle d'érosion hydraulique de **Mei et al. (2007)**, enrichi des améliorations et de l'érosion thermique de **Jákó et Szirmay-Kalos (2011)**. Sur une grille de 1024 × 1024 cellules, une itération de simulation prend environ **1 ms**, ce qui laisse le temps de calculer plusieurs dizaines d'années géologiques par image affichée.

<p align="center">
  <img src="compte_rendu/images/resultat_global.png" width="820" alt="Vallée alpine érodée, avec des rivières chargées de sédiments">
</p>

## Le problème

Les terrains générés par bruit (Perlin, fractales) sont rapides à produire mais manquent de réalisme : il leur manque les vallées, les lits de rivières et les cônes de déjection que creuse l'eau. Simuler l'érosion corrige ce défaut, mais le calcul est coûteux. Dans le cinéma, il se fait hors ligne. Ici, l'objectif est un outil **interactif**, qui tient dans le budget de 16,6 ms d'une image à 60 FPS, affichage compris.

<p align="center">
  <img src="compte_rendu/images/perlin_vs_erosion.png" width="820" alt="Le même relief procédural, avant et après érosion"><br>
  <em>Le même relief procédural, avant (à gauche) et après érosion (à droite).</em>
</p>

## Le modèle

### Une grille plutôt que des particules

Deux familles de méthodes existent. L'approche **lagrangienne** suit des milliers de gouttes d'eau, mais quand elles s'accumulent dans les vallées, plusieurs threads du GPU écrivent dans la même case mémoire. L'approche **eulérienne**, retenue ici, découpe le terrain en une grille fixe : chaque cellule ne fait que lire ses voisines et calculer ce qui entre et ce qui sort. Chaque cellule devient un thread indépendant, sans conflit d'écriture.

### Le modèle des tuyaux virtuels

L'eau suit les équations en eaux peu profondes (*shallow water*) : chaque cellule est une colonne d'eau, reliée à ses 4 voisines par des tuyaux virtuels. Le débit dans chaque tuyau dépend de la différence de hauteur totale (roche + eau) entre les deux cellules.

<p align="center">
  <img src="compte_rendu/images/pipe_model.png" width="480" alt="Schéma du modèle des tuyaux virtuels">
</p>

### Les passes de simulation

Chaque itération enchaîne des compute shaders, dans cet ordre :

| Passe | Shader | Rôle |
|---|---|---|
| 1. Apport d'eau | `water_increment.glsl` | Pluie uniforme et source de rivière placée à la souris |
| 2. Flux | `flux_compute.glsl` | Débit dans les tuyaux virtuels, mis à l'échelle (facteur K) pour ne jamais retirer plus d'eau qu'une cellule n'en contient |
| 3. Mise à jour de l'eau | `water_update.glsl` | Nouvelle hauteur d'eau et champ de vitesse |
| 4. Érosion et dépôt | `erosion_deposition.glsl` | Compare la capacité de transport de l'eau à sa charge en sédiments : l'eau arrache la roche ou la dépose |
| 5. Transport | `sediment_transport.glsl` | Déplacement des sédiments avec le courant (advection semi-lagrangienne) |
| 6. Évaporation | `evaporation.glsl` | Évaporation de l'eau stagnante et en mouvement |
| 7. Érosion thermique | `thermal_flux.glsl`, `thermal_apply.glsl` | Éboulement des pentes trop raides |

Le **pas de temps** respecte la **condition CFL** : l'eau ne doit jamais traverser plus d'une cellule par itération, sans quoi la simulation diverge.

### Améliorations de Jákó et Szirmay-Kalos

- **Diminution hydraulique** : l'érosion s'atténue avec la profondeur de l'eau. Sans elle, l'eau creuse indéfiniment le fond des lacs ; avec elle, les sédiments se déposent et forment des deltas.
- **Collision 3D** : l'érosion dépend de l'angle d'impact du courant sur le relief (produit scalaire avec la normale du terrain), et non d'une simple pente 2D. Le courant érode davantage quand il percute un obstacle de face.
- **Couplage volumique** : les sédiments en suspension occupent un volume dans la colonne d'eau, ce qui évite les oscillations de la surface.

### Érosion thermique

L'eau seule laisse des falaises parfaitement verticales. L'érosion thermique fait s'effondrer la roche dès que la pente dépasse un angle critique (angle de repos). Elle est évaluée sur les **8 voisins** de chaque cellule (voisinage de Moore), ce qui donne des cônes d'éboulis circulaires. L'angle de repos dépend de la **dureté locale** : la roche dure en altitude garde des pics escarpés, les vallées s'affaissent en pentes douces.

![Érosion thermique : un relief en marches avant et après effondrement](compte_rendu/images/comparaison_thermique.png)

## Architecture GPU

- **Compute shaders** (OpenGL 4.3) plutôt que le détournement des fragment shaders utilisé en 2007, où les données étaient stockées dans les couleurs des pixels.
- **Double tamponnage (ping-pong)** : chaque passe lit un état figé et écrit dans une seconde texture, puis les rôles s'inversent. Des barrières mémoire synchronisent les passes. Sans cela, une cellule pourrait lire la valeur que sa voisine est en train d'écrire.
- **Découplage temporel** : la simulation physique tourne indépendamment de l'affichage, avec plusieurs itérations par image. À l'échelle choisie (1 seconde de simulation = 10 000 ans), un pas de temps de 0,0015 et 10 itérations par image à 60 FPS, **une seconde à l'écran représente 9 000 années géologiques**.

## Résultats

### Performances

Mesures sur une grille de 1024 × 1024 cellules (Ryzen 5 2600 et Radeon RX 5700), comparées aux résultats publiés :

| Implémentation | Temps par itération | Images par seconde |
|---|---|---|
| **Ce projet, GPU (compute shaders)** | **≈ 1 ms** | **≈ 1000** |
| Jákó et Szirmay-Kalos (2011) | ≈ 15 ms | ≈ 66 |
| Mei et al. (2007) | ≈ 17 ms | ≈ 59 |
| Ce projet, version CPU | ≈ 1700 ms | ≈ 0,6 |

Les articles de référence ont été mesurés sur le matériel de l'époque (Pentium 4 et GeForce 8800 GTX pour Mei et al.). Pour comparer sans ce biais matériel, le simulateur existe aussi en **version CPU** complète, sélectionnable dans l'interface. Le temps GPU de chaque passe est mesuré avec des *timer queries* OpenGL.

### Sur des terrains réels

Le simulateur importe des cartes de hauteur réelles. Ici, les Alpes françaises avant et après l'équivalent de 25 millions d'années d'érosion :

| Avant | Après |
|:---:|:---:|
| ![Alpes françaises avant érosion](compte_rendu/images/alpes_francaises.png) | ![Alpes françaises après érosion](compte_rendu/images/alpes_francaises_fin.png) |

Le **mode scientifique** affiche la concentration en sédiments transportés par l'eau :

<p align="center">
  <img src="compte_rendu/images/vue_scientifique.png" width="520" alt="Mode scientifique : concentration en sédiments">
</p>

## Compilation et lancement

Dépendances (Debian / Ubuntu) : CMake 3.10+, un compilateur C++17, GLFW, GLEW et GLM. Dear ImGui et stb_image sont fournis dans `hydraulic_erosion/include/`.

```bash
sudo apt install build-essential cmake libglfw3-dev libglew-dev libglm-dev
cd hydraulic_erosion
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
cd build
./hydraulic_erosion
```

Les shaders et les cartes de hauteur sont copiés dans `build/` à la compilation : lancez le programme depuis ce dossier. Une carte graphique compatible **OpenGL 4.3** est nécessaire.

Sous Wayland, le message `Failed to initialize GLEW: Unknown error` peut s'afficher au démarrage : il est sans conséquence, la simulation se lance normalement.

## Utilisation

| Commande | Action |
|---|---|
| Clic gauche + glisser | Tourner autour du terrain |
| Clic droit + glisser | Déplacer la caméra |
| Molette | Zoomer |
| `Échap` | Quitter |

Le panneau **ImGui** permet de tout régler en direct :

- **Simulation** : itérations par image, pas de temps, pluie, évaporation, gravité, section des tuyaux ;
- **Érosion** : capacité de transport, dissolution, dépôt, intensité de l'érosion thermique, angle de repos ;
- **Terrain** : génération procédurale (graine, fréquences, hauteurs) ou carte de hauteur réelle (Alpes, Grand Canyon, Népal, La Réunion, lac Titicaca…) ;
- **Rivière** : placement de la source à la souris, débit et rayon ;
- **Affichage** : GPU ou CPU, V-Sync, mode scientifique.

## Structure du dépôt

```text
.
├── hydraulic_erosion/
│   ├── hydraulic_erosion.cpp     Application : fenêtre, interface, pipeline GPU, rendu
│   ├── hydraulic_erosionCPU.cpp  Version CPU complète, pour la comparaison
│   ├── shaders/                  Passes de simulation (compute) et rendu du terrain
│   ├── heightmaps/               Cartes de hauteur réelles
│   └── include/                  Dear ImGui, stb_image
├── compte_rendu/                 Compte rendu du TER (LaTeX, PDF et images)
└── TER_2025_….pdf                Sujet du TER
```

## Équipe

| Membre | Contributions |
|---|---|
| **César Charbey** | Pipeline de compute shaders, érosion thermique (éboulis, dureté locale), collision 3D et couplage volumique (Jákó), maillage et rendu du terrain et de l'eau, mode scientifique, compte rendu, vidéo de démonstration |
| **Jérémy Nicolas** | Calcul des flux par tuyaux virtuels et mise à jour de l'eau (passes 2 et 3), condition CFL, découplage temporel et années géologiques, version CPU, mesures de performance et benchmark |
| **Thomas Barascud** | Apport d'eau et évaporation (passes 1 et 6), source de rivière, diminution hydraulique (Jákó), double tamponnage, génération procédurale du terrain, import de cartes de hauteur |
| **Lucas Paulo** | Érosion, dépôt et transport des sédiments (passes 4 et 5), interface ImGui, caméra |

La gestion des bords de la carte a été partagée entre Thomas et Lucas. L'état de l'art et la soutenance ont été préparés par toute l'équipe.

Dépôt d'origine : [CesarCharbey/ErosionSimulation](https://github.com/CesarCharbey/ErosionSimulation).

## Références

1. X. Mei, P. Decaudin et B. Hu. *Fast Hydraulic Erosion Simulation and Visualization on GPU.* Pacific Graphics 2007, p. 47-56.
2. B. Jákó et L. Szirmay-Kalos. *Fast Hydraulic and Thermal Erosion on the GPU.* Eurographics 2011 (Short Papers), p. 57-60.
3. S. Nilles, J. Günther, M. Wagner et C. Müller. *3D Real-Time Hydraulic Erosion Simulation using Multi-Layered Heightmaps.* Vision, Modeling, and Visualization (VMV) 2024.
