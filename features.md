# Features

Registre des fonctionnalités de l'addon : une fiche par fonction, avec son
but, ses interactions et les documents qui la décrivent. Lu par Project Hub
(onglet Features), au même format que le mecaniques.md d'un jeu. Tenu à
jour par Claude quand il crée, change ou coupe une fonction.

Format d'une fiche (garder les noms de champs, une ligne chacun) :
- `type` : famille de la fonction (testeur, stats, intégration, propre au
  jeu).
- `parent` : titre de la fiche qui la regroupe (facultatif).
- `statut` : à définir, à faire, en cours, à retravailler, fait ou coupé.
- `but` : à quoi elle sert, en une phrase.
- `commandes` : gestes ou raccourcis, « ; » entre deux.
- `relations` : une sous-ligne par interaction, « ce qu'on touche → effet ».
- `liens` : autres fiches liées, par leur titre.
- `docs` : fichier.md › section ; « ; » entre deux.
- `tests` : noms des fichiers de test, « ; » entre deux (facultatif).
- `projets` : projets pour lesquels la fonction est propre, « ; » entre
  deux. Sans ce champ, la fonction est commune à tous les jeux.

## Testeur de niveau
- type : testeur
- statut : fait
- but : enregistrer une partie depuis le départ d'un niveau et prouver qu'il est faisable.
- relations :
  - Debug menu QA > Testeur de niveau → enregistrer, arrêter, annuler
  - Partie (QARun .tres) → entrées image physique par image physique, parcours, événements, fin
- liens : Rejeu de régression, Parcours
- docs : README.md › Utilisation ; README.md › Fichiers
- tests : test_qa

## Rejeu de régression
- type : testeur
- parent : Testeur de niveau
- statut : fait
- but : rejouer une partie après un changement du niveau ou de la physique et dire si elle passe toujours.
- relations :
  - Même fin, même durée, même parcours → réussite
  - Ligne de commande --qa-replay --qa-exit → code 0 ou 1, pour l'intégration continue
- docs : README.md › Utilisation ; README.md › Limites (V1)
- tests : test_qa

## Parcours
- type : testeur
- parent : Testeur de niveau
- statut : fait
- but : dessiner sous le niveau le chemin de la référence et de la partie en cours.
- relations :
  - Référence en blanc, partie en bleu, événements en rose, départ vert, arrivée jaune
  - Première divergence de plus de 0,5 px → en rouge
- docs : README.md › Parcours

## Vidéo d'une partie
- type : testeur
- parent : Testeur de niveau
- statut : fait
- but : enregistrer la vidéo d'une partie rejouée.
- relations :
  - Vidéo → deuxième instance du jeu avec --write-movie, AVI dans user://qa/videos
- docs : README.md › Fichiers

## Stats des joueurs
- type : stats
- statut : fait
- but : savoir ce que font les joueurs d'un jeu sorti : temps, niveaux, morts, crashs, machine.
- relations :
  - Une session par lancement → temps de jeu et de pause, dernier niveau, compteurs par niveau
  - Session pas fermée → marquée crashed au lancement suivant, avec la fin du log
  - FPS, OS, processeur, carte graphique, écran, langue, version → joints à la session
- liens : Envoi vers Google Sheet, Consentement
- docs : README.md › Stats des joueurs
- tests : test_stats

## Consentement
- type : stats
- parent : Stats des joueurs
- statut : fait
- but : demander l'accord du joueur au premier lancement, rien n'est écrit sans lui.
- relations :
  - Refus → ce qui n'est pas parti est effacé
  - settings_menu → réglage « partager les stats »
- docs : README.md › Paramètres du projet
- tests : test_smoke

## Envoi vers Google Sheet
- type : stats
- parent : Stats des joueurs
- statut : fait
- but : recevoir les sessions gratuitement dans une Google Sheet (sessions, niveaux, morts, brut).
- relations :
  - qa/stats/upload_url → POST JSON de chaque session
  - Pas de réseau → la session repart au lancement suivant
- docs : README.md › Recevoir les sessions (Google Sheet, gratuit)

## Fenêtre Stats
- type : stats
- parent : Stats des joueurs
- statut : fait
- but : voir la session en cours et les totaux du poste depuis le debug menu.
- relations :
  - Boutons → Envoyer, Ouvrir le dossier, Quitter comme un crash
- docs : README.md › Code

## Adaptateurs du jeu
- type : intégration
- statut : fait
- but : brancher le testeur et les stats sur les niveaux et les signaux de chaque jeu.
- relations :
  - QAAdapter → niveau en cours, chargement, position suivie, fin de partie
  - QAStatsAdapter → niveau, événements et compteurs ; sans lui, managers de project_init
- docs : README.md › Adaptateur (à redéfinir) ; README.md › Adaptateur (facultatif)

## QA de Gringo
- type : propre au jeu
- statut : fait
- but : tester les niveaux de Gringo et suivre ce que font ses joueurs.
- relations :
  - Testeur → position de Gringo, événements saut, chapeau, stomp, torpille, mort
  - Stats → compteurs jump, hat_throw, stomp, torpedo, assistances ; morts avec position, sorties
- projets : ProjetGringo
