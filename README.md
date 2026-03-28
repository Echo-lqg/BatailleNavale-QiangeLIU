# Bataille Navale

Projet Java — Jeu de bataille navale avec interface graphique (Swing) et mode texte.

Chaque joueur place ses bateaux sur sa grille. Ensuite on tire à tour de rôle sur la grille de l’autre. Le but est de couler tous les navires de l’adversaire.

## Ce que le projet fait
On peut choisir la taille de la grille. La flotte (nombres et longueurs des navires) est fixée dans le code. Il y a un mode avec saisie dans la console (`JoueurTexte`), un mode avec fenêtre graphique (`JoueurGraphique`), et un joueur automatique (`JoueurAuto`) pour jouer contre l’ordinateur ou tester.

## Fichiers importants

- `BatailleNavale.java` — lance le jeu et la fenêtre principale
- `Joueur.java` — classe de base pour un joueur (abstraite)
- `JoueurTexte`, `JoueurGraphique`, `JoueurAuto` — les trois types de joueurs
- `GrilleNavale.java` — la grille, les navires et les tirs
- `Navire.java`, `Coordonnee.java` — un bateau et une coordonnée

| Fichier / Classe        | Rôle |
|-------------------------|------|
| `BatailleNavale.java`   | Point d’entrée et fenêtre principale |
| `Joueur.java`           | Classe abstraite de joueur |
| `JoueurTexte.java`      | Joueur en mode console |
| `JoueurGraphique.java`  | Joueur avec interface graphique |
| `JoueurAuto.java`       | Joueur automatique (IA) |
| `GrilleNavale.java`     | Grille et logique des navires / tirs |
| `GrilleNavaleGraphique.java` | Affichage graphique d’une grille navale |
| `GrilleGraphique.java`       | Composant graphique de base pour une grille |
| `Navire.java`                | Modélisation d’un navire |
| `Coordonnee.java`            | Représentation d’une coordonnée |
| `JoueurAvecGrille.java`      | Classe intermédiaire pour les joueurs liés à une grille |
| `FenetreJoueur.java`         | Fenêtre Swing : grille de défense et grille des tirs |

## Règles du jeu (version implémentée)

- Chaque joueur possède une grille carrée de taille configurable (saisie dans le menu).
- Les navires ont des longueurs données par un tableau dans le code : par défaut `{ 5, 4, 3, 3, 2 }` dans `BatailleNavale.java` (cinq bateaux, flotte type classique).
- Un navire ne peut ni se chevaucher avec un autre ni lui être adjacent (pas de contact latéral ou diagonal) : voir `GrilleNavale.ajouteNavire`.
- Pour les joueurs **texte** et **automatique**, le placement des bateaux est **automatique** (`placementAuto`) ; le joueur **graphique** place ses navires via l’interface (`FenetreJoueur`).
- Ensuite les joueurs tirent à tour de rôle sur la grille adverse ; le premier qui coule toute la flotte adverse gagne (logique gérée dans les classes `Joueur*`).

## Déroulement d’une partie

1. Exécuter `BatailleNavale` : une fenêtre de menu s’ouvre.
2. Indiquer la **taille de la grille**, les **noms** des deux joueurs et le **type** de chacun (graphique, texte ou automatique).
3. Valider : les fenêtres ou la console s’ouvrent selon les choix ; la partie peut commencer.

Pour le mode **Joueur automatique**, une fenêtre peut rester visible pour suivre les actions de l’ordinateur.

## Prérequis

- **JDK** 11 ou supérieur (Java avec **Swing** ; le projet utilise un **module** Java, voir `src/module-info.java`)

## Configuration

La **taille** de la grille se choisit dans l’interface au démarrage. Le **nombre et les tailles des navires** correspondent au tableau `taillesNavires` dans la méthode `creerJoueur` de `BatailleNavale.java` : modifiez ce tableau pour changer la composition de la flotte avant compilation.

## Compilation et exécution

Les sources sont sous `src/` : package `batailleNavale` et module `bataillenavale` (`src/module-info.java`). Exécuter les commandes **depuis la racine du projet** (dossier qui contient `src/`).

```bash
# Créer le dossier de sortie (une fois)
mkdir -p bin

# Compilation
javac -encoding UTF-8 -d bin src/module-info.java src/batailleNavale/*.java

# Exécution (module-path)
java --module-path bin -m bataillenavale/batailleNavale.BatailleNavale
```

Sous **Windows** (PowerShell ou `cmd`), si `mkdir -p` n’est pas disponible : `mkdir bin` une fois, puis les mêmes lignes `javac` et `java`.

Sous **Eclipse** ou un autre IDE : le dossier source du projet est **`src`** (racine du module). Lancer la classe `batailleNavale.BatailleNavale` (méthode `main`).

## Dépannage (courant)

- **« Veuillez entrer un nombre entier pour la taille »** : la taille de grille n’est pas un entier valide.
- **« Veuillez sélectionner un type de joueur »** : aucun mode n’est coché pour un des deux joueurs avant de lancer la partie.

## Auteur

Qiange LIU