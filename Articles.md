## Design Science in Information System Research, MIS Quarterly

Design Science est un processus de résolution de problème. Le principe est de concevoir des artéfacts, en évaluant ces artéfacts nous allons résoudre d'autres problèmes ce qui va nous permettre de réaliser de nouveaux artéfacts. C'est donc une méthode itérative.

Le processus de conception est une séquence d'activités d'expertise produisant un produit innovant (design artifact/l’artéfact de conception). L'évaluation de l'artéfact fournit ensuite un feedback et une meilleur compréhension du problème afin d'améliorer la qualité du produit et du processus de conception.

Un artéfact peut être de 4 types, constructions (constructs),modèles (models),méthodes (methods) et instanciations (instantiations):
* Les constructions (constructs) fournissent le vocabulaire et la symbolique utilisée pour définir les problèmes et les solutions.
* Les modèles (models) utilisent les constructions pour représenter une situation réelle,  ils nous aident à comprendre les problèmes et les solutions.
* Les méthodes (methods) définissent les processus.
* Les instanciations (instantiations) montrent que les constructions,modèles,méthodes peuvent être implémentés dans un système fonctionnel.




Behavorial science : Explications de phénomène.

### Lignes de conduite pour la "Design Science" dans la cadre de recherche dans le domaine des système d'informations (Design Science Research Guidelines)

1. _La conception en tant qu'artéfact (Design as an Artifact)_
La recherche doit produire un artéfact viable.
1. _Relever les problèmes (Problem Relevance)_
L'objectif est de développer des solution technologique à des problèmes métiers.
1. _Évaluer la conception (Design Evaluation)_
La valeur, la qualité et l'efficacité d'un artéfact doit être démontré avec des méthodes d'évaluations bien exécutées
1. _Contributions à la recherche (Research Contributions)_
La recherche doit fournir une contribution dans le domaine de la conception de l'artéfact, dans les méthodologies de conception.
1. _Rigueur de la recherche (Research Rigor)_
La recherche doit être effectué en appliquant des méthodes rigoureuse
1. _La conception comme processus de recherche (Design as a Search Process)_
La recherche pour la production d'un artéfact doit être fait sur d
1. _Communication sur la recherche (Communication of Research)_
La recherche doit être présenté du côté technologique mais aussi managérial.


***


## Preparing a Negotiated R&D Portfolio with a Prediction Market

Les marchés de prédiction sont des marchés de contrat à terme (future) dont les actifs sont liés à un projet particulier. Ces marchés incorporent une grandes quantités d'information éparpillées sur plusieurs acteurs ayant des intérêts différents. L'information est automatiquement agrégée en un prix d'équilibre, ce prix représentant la valeur du projet.

Différents nom pour "Prediction markets" : "idea futures markets","information markets","virtual stock markets","securities trading of concepts markets".

Les marchés de prédiction apportent souvent de meilleures prédictions que des experts.

Wolfers a démontré que le succès d'un marché de prédiction dépend de sa capacité à attiré des traders non-informés.  Pour résoudre ce problème, un marché peu proposer différente méchanique de trading et de récompense.

Servan-Schreiber a démontré que un marché avec argent virtuel fonctionne autant bien qu'un marché avec argent réel.

Il est conseillé d'utiliser un market-maker automatique dans un marché de prédiction ce qui permet aux traders d'exprimer leurs prédictions à n'importe quel moment et peu importe les positions des autres traders.

Différents types de prédiction : 
* oui/non : "Nous vendrons 12000 ordinateurs en mars 2013"
* linéaire : "Combien d'ordinateur vendrons-nous en mars 2013 ?"
* discrète : "Le projet MarMix sera finit en" a) 2013 b) 2014 c) 2015

Les gens s'intéressent aux prédictions dans leur domaine de travail(field of work) (dans le cas de scientifique).

Il faut donner aux traders assez d'information pour optimiser son ROI.
* graphes
* historiques
* traders les plus actifs
* top10 des gains,mouvements,pertes.

"logarithmic market-maker mechanism" de Hanson : pas adapté à des expériences à grandes échelles. Il 
réagit de manière excessive si on place plusieurs petits ordres et ce qui permet aux traders de faire des profits disproportionnés. 

5 propositions de conception d'un marché de prédiction (pour la R&D):
Utiliser un indicateur sous la forme d'un prix rend les évaluations compréhensible par tous les acteurs
Intégration d'un méchanisme facile pour les IPO (pas de barrière ou de processus de sélection).
Un marché devrait cacher les méchanismes financiers, les utilisateurs ne sont pas familiés avec ces méchanismes.
Utiliser une combinaison de sessions en groupes et individuelles.
Un marché de prédiction pour la R&D devrait utiliser un market-maker automatique (Plus réactif et fluide).


***

## Prediction Markets as Web 2.0 Tools for Enterprise 2.0

Fama a découvert que chaque morceau d'information détenu par les participants est agrégé par le prix d'une prédiction.

Il est important que les participants possèdent des compétences et des profiles différents sinon le marché ne sera pas autant effectif.

La motivation que les traders ont à trader sur un marché est le facteur principal du succès ou de l'échec de ce marché de prédiction.

Techniques pour encourager participation (Siegel) :
* Utiliser des blogs, newsletters, mailing pour attirer l'attention des traders
* Utiliser des données créées par les traders pour découvrir d'autres idées
* Utiliser les meilleurs joueurs comme vecteur de communication
* S'assurer que les hauts managers sont impliqués et qu'ils communiquent là-dessus
* Une loterie est plus efficace que de donner des prix aux meilleurs traders.
* Utiliser la compétition déjà existante entre personne de l'organisation.

Un marché doit être transparent. Tous le monde doit avoir accès au consensus découlant des transactions effectuées par les employés (valeur d'un titre).

## Prediction Markets as Decision Support Systems

L'article explique comment le parti républicain aurait pu faire compétition à Bill Clinton à l'aide des marchés de prédiction. Le IEM (Iowa Electronic Markets) a évalué que Powell aurait été un bien meilleur adversaire à Clinton que Dole, en expliquant mathématiquement que les votes que Powell recevait faisait baisser ceux de Clinton.

Beaucoup de formules dans l'article qui pourront être intéressantes dans la suite du projet.

## A dynamic pari-mutuel market for hedging, wagering, and information aggregation

Un "Dynamic pari-mutuel" (DPM) peut être vu comme un hybride en un "para-mutuel market" et un "continuous double-auction market" (CDA).

Il y a toujours un market maker prêt à acheter des ordres mais il n'y a pas de market-maker prêt à vendre des ordres, la vente est réalisée via un méchanisme de CDA.

Dans un CDA : Un moyen de provoquer de la liquidité est de pourvoir un market-maker qui est prêt à acheter et à vendre un grand nombre d'ordre. On appelle ce méchanisme un "continuous double-auction market with market maker" (CDAwMM).

Un market maker est un trader comme les autres sauf qu'il est prêt à acheter/vendre beaucoup un gros volumes d'échange. Il peut être automatique ou une personne. L'ajout d'un market maker augmente la liquidité.  Ceci expose le market maker à des risques.

Dans un DPM, chaque dollar achète une part dans le gain/la récompense dépendant de l'état des paris au moment de l'achat. Un pari sur A quand tout le monde parie sur B offre un meilleur profit que un pari sur A quand tout le monde parie sur A. A chaque instant, un certain montant achète un certain nombre de part.

Soit trois propriétés d'un marché : 
1. La garantie de la liquidité
2. Pas de risque pour l'institution du marché
3. Incorporation continue de l'information

Un DPM respecte les trois propriétés.
Un CDA respecte 2 et 3.
Un CDAwMM respecte 1 et 3.

Dans un DPM, un trader peut retirer son argent directement pour mettre fin un gain ou une perte.

## Prediction Markets : Fundamentals , Key Design Elements , and Applications

L'article regroupe les notions des autres articles.

Les éléments clés de design :
* La spécification des contrats
* Le méchanisme de trading
* Les incitations pour s'assurer que les traders révéle de l'information
* La diversité d'information
* Le désaccord entre les traders est désirable, la sélection de ceux-ci est un élément clé

On y apprend les différents marchés de prédiction existant avec une comparaison de ceux-ci.

Il faut penser, si on a un contrat prédictif sur un bien, que va-t-il se passer si l'entreprise arrête de le produire ?

Yahoo’s Tech Buzz game implémente le DPM de Pennock.

## The Promise of Prediction Markets


Très peu intéressant. Explique ce que c'est un marché de prédiction en bref et ils parlent principalement des lois aux USA concernant les jeux d'argent.

## Five Open Questions about Prediction Markets

* Comment pouvons-nous attirer les traders non-informés ?
Le succès d'un marché de prédiction dépend de façon critique à la capacité à attirer des traders non-informés.
* Comment pouvons-nous équilibrer les intérêts ?
En 2004 Yasser Arafat est tombé malade alors qu'il existant un contrat sur son départ de l'état Palestinien. Le problème est que souvent un contrat est présenté par une simple phrase et donc ne stipulait pas ce qu'il se passait dans des cas comme ceci.
* Comment pouvons-nous gérer les manipulations ?
Des supporters de Pat Buchanan ont essayé de faire monter le prix sur l'IEM. Le prix est revenu à la normal après 24 heures.
Il est donc important que le marché revienne au prix correspondant à l'information agrégée.
* Comment pouvons-nous nous assurer de la calibration/l'étalonnage sur les petites probabilités  ?
Les gens ne sont pas "calibrés" pour les petites probabilités comme certains psychologues l'ont démontrés.
* Comment pouvons-nous séparer la cause de la corrélation ?
Dans le cadre politique, quand nous avons plusieurs contrats, il est difficile de comprendre si un le mouvement d'un contrat est la cause du mouvement d'un autre ou si les deux contrats sont simplement corrélés.






