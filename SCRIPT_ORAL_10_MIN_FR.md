# Script oral — Taquin : Puzzle Challenge

**Durée de présentation : 10 minutes maximum.** Les 5 minutes de questions commencent après la conclusion et disposent d'un chronomètre séparé.

Les 18 scènes totalisent exactement 10:00. Le texte est calibré pour une présentation orale claire. La démonstration complète de l’application est remise séparément en vidéo.

## 1. Ouverture — 0:25
Bonjour à toutes et à tous. Nous présentons Taquin : Puzzle Challenge, réalisé dans le cadre du module de Programmation Orientée Objet. Notre objectif était de développer une application complète, structurée et testable, en mettant en pratique la POO et un algorithme de résolution.

## 2. Contexte et problématique — 0:25
Le Taquin semble simple, mais sa réalisation demande de gérer une grille, des déplacements contraints, la solvabilité, une interface réactive et une recherche de solution. Notre question était donc : comment construire un jeu complet sans mélanger les règles, l’intelligence artificielle et l’affichage ?

## 3. Objectifs et besoins — 0:25
Nous avons défini les fonctions attendues : démarrer une partie, déplacer les tuiles, annuler, recommencer, mettre en pause, demander un indice et lancer la résolution. Nous avons aussi fixé des exigences de fiabilité, de réactivité, de testabilité et de sauvegarde.

## 4. Démarche de développement — 0:35
Notre démarche a suivi quatre étapes. D’abord, la logique pure dans `game_logic.py` : grille, déplacements, mélange solvable et victoire. Ensuite, le solveur A* dans `solver.py`. Puis, la présentation avec les écrans Canvas, les widgets et les animations. Enfin, les services audio, la sauvegarde JSON et l’intégration. Le cœur du jeu a donc été testé avant l’interface.

## 5. Choix techniques — 0:20
Python était le langage du module. Tkinter fournit la fenêtre et Canvas permet de dessiner l’interface. `heapq` sert à la priorité A*, `threading` aux calculs longs et JSON à la persistance. Pillow reste optionnel pour le mode image.

## 6. Fonctionnalités — 0:20
L’application propose les grilles 3×3 et 4×4, trois difficultés, les commandes souris et clavier, le chronomètre, l’annulation, la pause, les indices, la résolution automatique, les records, les sons et les paramètres. La démonstration complète sera remise séparément en vidéo.

## 7. Architecture — 0:40
Le programme est organisé en quatre couches. La logique pure gère la grille et les règles. La couche IA contient le solveur. La présentation regroupe les écrans, le plateau et les widgets. Les services gèrent les sons et les données JSON. Un choix central est que `game_logic.py` et `solver.py` n’importent jamais Tkinter. Ils peuvent donc être testés sans fenêtre, ce qui réduit le couplage.

## 8. Exemple d’implémentation — 0:40
Prenons le déplacement d’une tuile. `EcranJeu` reçoit le clic et demande à `Plateau` de convertir les coordonnées en index. Il appelle ensuite `Partie.jouer(index)`, qui valide, applique et historise le coup. Si le mouvement est accepté, l’interface déclenche le son, l’animation et les statistiques. Sinon, l’état reste inchangé et le joueur reçoit un retour visuel et sonore.

## 9. Classes et objets — 0:35
Le rapport recense vingt-deux classes. `Partie` regroupe l’état et les actions d’une partie. `Application` coordonne la fenêtre et l’exécution. `EcranBase` fournit le comportement commun des écrans. `Plateau` dessine et anime les tuiles sans gérer les règles. `GestionnaireSons` isole l’audio. `ResultatResolution` transporte le résultat du solveur.

## 10. Encapsulation et héritage — 0:30
L’encapsulation est illustrée par la propriété `volume` de `GestionnaireSons` : son setter limite la valeur entre zéro et cent. `_volume` reste toutefois accessible par convention, car Python n’impose pas une confidentialité stricte. Pour l’héritage, les quatre écrans dérivent de `EcranBase`, lui-même basé sur `tk.Canvas`.

## 11. Abstraction et polymorphisme — 0:30
`EcranBase` déclare `construire()` avec `NotImplementedError` : c’est une abstraction par convention, pas une classe formelle `abc.ABC`. Le polymorphisme apparaît dans `layout()` : la méthode réalise les étapes communes, puis appelle `construire()`. Le contenu dépend alors de l’écran réel.

## 12. Composition et modularité — 0:25
`Application` possède une `Partie` et un `GestionnaireSons`, tandis que `EcranJeu` possède un `Plateau`. Cette composition sépare les responsabilités. La modularité apparaît aussi dans `BoutonNeon`, réutilisé plus de quarante fois, et dans `Planificateur`, qui centralise les animations.

## 13. Mélange solvable — 0:30
Pour garantir la solvabilité, nous partons de la grille résolue et effectuons des déplacements légaux successifs. Nous ne mélangeons donc pas arbitrairement une grille pour la vérifier ensuite. Chaque état obtenu reste atteignable depuis la solution. La profondeur varie selon la taille et la difficulté, de 12 à 150 coups.

## 14. A* et heuristiques — 1:15
Pour la résolution, nous avons choisi A*. Sa fonction d’évaluation est `f(n) = g(n) + h(n)`. `g(n)` représente le coût déjà payé ; `h(n)` estime le coût restant. La distance de Manhattan additionne, pour chaque tuile, l’écart horizontal et vertical entre sa position actuelle et sa position finale. Nous ajoutons les conflits linéaires : deux tuiles dans leur ligne ou colonne cible, mais dans l’ordre inverse, doivent se dépasser et nécessitent des déplacements supplémentaires. Le rapport décrit une heuristique admissible combinant Manhattan et deux fois le nombre de conflits. La file de priorité `heapq` sélectionne l’état le mieux évalué. Lorsque la recherche termine avec succès, cette heuristique admissible permet d’obtenir une solution optimale.

## 15. Concurrence et performances — 0:40
Le solveur s’exécute dans un thread séparé. Le thread Tkinter surveille le résultat avec `after` et reste le seul à manipuler les widgets. Un compteur de génération écarte les résultats obsolètes. La recherche est limitée à 60 secondes et un million d’états. Les mesures du rapport vont de moins de 0,01 seconde en 3×3 à 24 secondes sur un cas 4×4 documenté.

## 16. Défis et limites — 0:40
Un défi important était de garder l’interface réactive pendant A*. Nous avons séparé les threads et ajouté l’annulation ainsi que l’invalidation des anciens résultats. Le rapport assume aussi plusieurs limites : attributs publics de `Partie`, fichier `interface.py` volumineux, absence d’ABC formelle, dépendance aux lecteurs audio et limites d’A* sur les cas 4×4 profonds. Les pistes incluent IDA*, les bases de motifs et le découpage de l’interface.

## 17. Tests et validation — 0:40
Le rapport documente 108 tests automatisés réussis : 55 pour la logique et le solveur, 17 pour les modules et 36 pour l’interface. Ils couvrent les déplacements, la solvabilité, l’historique, les indices, l’optimalité sur des cas bornés, les sons, la persistance et les interactions. Les tests d’interface utilisent Xvfb. La séparation des couches facilite les tests sans fenêtre.

## 18. Conclusion — 0:25
Nous avons transformé une idée de jeu en une application organisée en quatre couches, avec vingt-deux classes, un solveur A* et des tests automatisés. Ce projet nous a permis d’appliquer la POO à travers de vrais choix de conception. Merci pour votre attention. Nous sommes prêts à répondre à vos questions.

---

## Questions — 5 minutes séparées
Les cinq minutes de questions commencent après la conclusion. Elles ne sont pas incluses dans les dix minutes de présentation.
