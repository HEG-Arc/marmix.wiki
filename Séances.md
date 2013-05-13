## Séance 1 - 12-03-2013

# Note de la séance

Les marchés de prédiction sont beaucoup utilisés dans la finance mais très peu dans le domaine des système d'information.

Ils ne fonctionnent pas dans tous les cas, cela dépend de leur design.

Inkling est trop simple. MarMix est trop complexe, il fonctionne bien avec des étudiants mais très peu avec des chercheurs.

Le but serait d'avoir une plateforme plus modulable.

On ne comprend pas pourquoi un marché de prédiction marche, pourquoi les gens sont dessus...

Design Science : Le but n'est pas de développer un produit qui marche. Le but est de justifier la conception, si on a un produit meilleur pourquoi est-il meilleur ?


Avoir un prototype à la fin du projet c'est bien mais c'est pas le plus important, l'important est de trouver une architecture, de la concevoir, de la justifier.

Bonne idée : Plateforme qui permet de choisir l'algorithme, choisir le market maker.

Le projet sera plutôt axé pour les entreprises que pour le public, d'avoir une plateforme dans les entreprises. Il faut trouver ce qu'il fonctionne.

Le but principal c'est pas d'avoir quelque chose de vendable, le but c'est que si on dit que notre projet est mieux qu'un autre, il faut expliquer pourquoi il est mieux.

La qualité de la conception et de l'architecture est plus importante que la qualité du code et du visuel.

L'architecture doit être bien réfléchit(best case architecture).

Exemple : (IdeaSphere)

Montreal utilise actuellement une simulation sur SAP, le but ce serait d'arriver avec un marché qu'on peut plugger simplement à leur (à un) système et de pouvoir ensuite le déployer dans les universités.

**Concernant l'organisation :**

Le journal de travail sera un wiki :
* Il n’y a pas besoin de noter les horaires
* Le wiki nous permet d’y retrouver des informations

On y écrit :
* ce qu’on y a lu
* l’intérêt de ce qu'on a lu
* les questions
* nos idées
* les concepts en anglais
* Les articles pas intéressants
* nos discussion
* nos recherches

L'évaluation est basé sur comment j'ai fais pour préparer mon modèle de recherche, l'architecture est-elle justifiable ?

2 prochains jours (14.03/15.03) : Clarifier le sujet, dégrossir. Rendez-vous en début de semaine prochaine (18.03-19.03)

Objectifs :
* Différence avec la bourse
* Que ce que le design de fabrication de market
* Le processus
* Comment créer la plateforme
Modèle de recherche
* - Avec/sans marketmaker
* - Architecture plugable
* - Où j'ai trouvé les choses et comment je me suis organisé avec


***

## Séance 2 - 18-03-2013

Séance axée sur le contenu du rapport.

* Processus -> modèle de recherche
* Idée de comment m'y prendre
* Restreindre le sujet par rapport à mon intérêt
* Parler de l'approche que je vais adopter
* Pour un problème à solutionner, parler de la façon dont je vais m'y prendre sans apporter de solution
* Générique en méthodologie
* Parler des données, l'architecture et du design
* Établir un framework ?
* Parler des problèmes de liquidité
* Parler des idées (plateforme flexible etc.)
* Justifier mais pas réinventer la partie économique
* Je dois effectuer le projet par rapport à ce que je sais faire
* Quel angle je veux prendre (par rapport à mes intérêts, où je suis bon)
* Créativité
* Pour le design -> proposer des guidelines pour un contexte
* Effectuer une contribution
* Parler de la manière, effectuer une réflexion




***

## Séance 3 - 28-03-2013

Discussion axée sur la journée du Mercredi 03.04 ou je participerai à une expérience à l'UNIL.

Dans ce jeu j'observerai 14 étudiants faisant partie d'un groupe d'investisseur, ils vont investir sur un marché prédiction assez d'essayer de prédire le bénéfice net de 8 équipes. Les investisseurs vont recevoir une note par rapport à leur portefeuille.

Cette expérience me permettra d'utiliser ces données pour mes recherches en observant les tendances et de récupérer un maximum d'info des traders du marché de prédiction.

Dr.Gaspoz me conseille de lire le chapitre Design de sa thèse de Doctorat. (Chapitre 4.7).

Il faut que je vienne avec des propositions pour les participants.
Quelques idées survenues pendant la séance :
* Des ordres stops
* Discuter ce qu'ils utilisent dans le dashboard.

## Séance 4 - 15.04.2013

* Découper la programmation en plusieurs parties
* Faire une planif à la fin de la modélisation + analyse technique
* Distinction actions long terme / court terme, choisir quelles actions vendre pour une même prédiction -> pas de regroupement
* Afficher les différents prix d'action de notre portefeuille (30 à 40) (20 à 39) (40 à 38)
* Rajouter plein d'aides en ligne -> infobulles, documentation, tutoriaux -> l'utilisateur doit comprendre tout ce qu'il se passe et tout ce qu'il fait.
* Algo puisse faire un ** calcul pour prévision ** en cas d'action et de pouvoir revenir en arrière
* Coût de transaction à choix
* Servir des intérêts sur le cash placé pour favoriser le placement à long terme ( intérets négatifs en cas de non placement et intérêts positifs en cas de placement)
* Verser des dividendes en fonction du portefeuille qu'on a.
* Récompenser les gens qui font des bonnes prédictions -> dividendes
* Joueurs fictifs -> moyen à avoir -> agent intelligent 

## Séance 5 - 02.05.2013

* Librairie Python pour les charts -> PChartDirector, il y avait aussi GD2 mais moyen
* Possibilité d'intégrer les données dans Excel -> bonne idée -> Inkling le permet
* Regarder MarketMaker de Zocalo (et MarMix) :  existe en Lisp aussi
* Modèle de données -> IDEOSPHERE, Inkling 
* Garantie (vente à découvert)
* IPO -> comment définit-on le prix d'ouverture
  - 5 jours, prix ouvert, faire matcher
  - Enchère
  - Que ce soit configurable
* Avoir un coût de transaction configurable
* Dividendes configurable

 Notes situés sur l'image du retour d'expérience HEC
* Avoir une simulation des conséquences de nos actions
* Avoir un portefeuille détaillé
* API de données -> REST + JSON
* Dashboard administrateur : qui fournit de l'info, qui en fait perdre ?