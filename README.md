# Laboratoire Harmonique Interactif 8.0
Exploration musicale interactive avec Python, synthèse sonore et visualisations harmoniques

Le Laboratoire Harmonique Interactif 8.0 est un environnement complet permettant d’explorer la théorie musicale de manière intuitive, sonore et visuelle. Conçu pour les musiciens, étudiants, compositeurs et passionnés de pédagogie musicale, il offre une interface interactive pour manipuler des gammes, des modes réels, des accords, des progressions harmoniques, des mélodies générées automatiquement et plusieurs visualisations comme le piano roll et le cercle des quintes. Le projet fonctionne entièrement en Python et utilise la synthèse sonore numérique pour produire des notes, des accords et des séquences harmoniques en temps réel.

## Fonctionnalités principales

### Gammes et modes réels
- Gamme majeure (ionienne)
- Gamme mineure naturelle (éolienne)
- Sept modes réels : ionien, dorien, phrygien, lydien, mixolydien, éolien, locrien
- Construction correcte à partir de la tonique choisie
- Gestion des octaves réelles pour une perception claire des différences modales
- Reproduction sonore fidèle grâce à la synthèse numérique

### Accords
- Triades : majeur, mineur, diminué, sus2, sus4
- Tétrades : maj7, 7, m7
- Construction harmonique réelle à partir de la tonique et de l’octave
- Reproduction audio polyphonique

### Progressions harmoniques
- II–V–I (majeur)
- I–IV–V
- I–VI–IV–V
- Choix du rythme (noires, blanches, syncope, ballade)
- Visualisation en piano roll
- Synchronisation avec la mélodie générée

### Mélodie automatique
- Génération d’une mélodie simple basée sur la gamme de la tonique
- Synchronisation avec la progression
- Timbre configurable

### Cercle des quintes
- Représentation graphique claire
- Mise en évidence de la tonique
- Mise en évidence des notes de l’accord sélectionné

### Synthèse sonore
Timbres disponibles :
- Sine (onde sinusoïdale pure)
- Organ (superposition d’harmoniques)
- Bell (attaque brillante et décroissance rapide)
- Strings (attaque progressive et sustain doux)

## Technologies utilisées
- Python 3
- NumPy (calculs musicaux et génération audio)
- Matplotlib (visualisations : piano roll, cercle des quintes)
- ipywidgets (interface interactive)
- IPython.display.Audio (lecture audio)

## Installation et exécution
1. Ouvrir le projet dans Google Colab (recommandé pour la gestion audio).
2. Copier-coller le notebook complet dans une cellule.
3. Exécuter toutes les cellules via « Runtime → Run all ».
4. Interagir avec l’interface :
   - choisir une tonique
   - sélectionner un mode
   - jouer des gammes et des accords
   - générer des progressions et des mélodies
   - visualiser le piano roll et le cercle des quintes

Aucune installation locale complexe n’est nécessaire.

## Structure du projet
/
├── README.md  
├── laboratoire_harmonique_8.ipynb  
└── assets/  
    ├── captures/ (optionnel)  
    └── audio/ (optionnel)

## Objectifs pédagogiques
Ce laboratoire a été conçu pour :
- illustrer les relations harmoniques de manière sonore et visuelle
- aider à comprendre les modes et leurs couleurs modales
- explorer les progressions harmoniques de façon intuitive
- servir de base à des projets de composition algorithmique
- offrir un outil interactif pour l’enseignement de la musique

## Construction des gammes et modes
Chaque gamme ou mode est construit à partir :
- d’une tonique
- d’un schéma modal réel (intervalles en demi-tons)
- d’une octave initiale

L’algorithme :
1. identifie la position de la tonique
2. applique les intervalles modaux
3. ajuste les octaves lorsque nécessaire
4. convertit chaque note en fréquence (Hz)
5. génère le son selon le timbre choisi

## Licence
Ce projet est distribué sous licence MIT. Vous êtes libre de l’utiliser, le modifier et le partager, à condition de conserver l’avis de copyright et la licence dans toute copie ou distribution.

## Contributions
Les contributions sont les bienvenues :
- nouveaux timbres
- nouveaux modes ou gammes
- améliorations pédagogiques
- visualisations supplémentaires
- export MIDI ou WAV

N’hésitez pas à proposer des idées ou ouvrir des issues.

## Contact
Projet développé avec intérêt pour la musique, la pédagogie et l’exploration sonore. Si vous souhaitez étendre le laboratoire, ajouter des fonctionnalités ou intégrer ce travail dans un projet artistique ou éducatif, vous pouvez contribuer ou entrer en contact via le dépôt GitHub.
