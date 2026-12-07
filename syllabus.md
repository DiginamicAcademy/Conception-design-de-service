# Conception et design de service

## Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Conception et design de service |
| Titre professionnel visé | Concepteur développeur d'applications (CDA), RNCP37873, niveau 6, délivré par le Ministère du Travail et des Solidarités |
| Fiche France Compétences | https://www.francecompetences.fr/recherche/rncp/37873/ |
| Blocs optionnels visés | Aucun : le cours ne déclare pas de bloc optionnel |
| Durée | 2 jours, soit 14 heures |
| Mode de déroulement | Mixte : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Un formateur ou une formatrice, en présentiel ou à distance |
| Effectif conseillé | 12 à 16 personnes, en équipes de 3 ou 4, jusqu'à 5 équipes |
| Évaluation | Restitution formative le jour 1 ; soutenance évaluée le jour 2 |
| Supports | Dépôt public du cours : https://github.com/DiginamicAcademy/Conception-design-de-service |

## Public visé

Apprenant·e·s du titre professionnel **Concepteur développeur d'applications (CDA)**, RNCP37873. Le module s'adresse à des concepteur·rice·s développeur·se·s d'applications, pas à des designers : il ne forme pas des designers de service en deux jours, mais donne les moyens de concevoir un service, et pas seulement une application, avant d'en tirer l'architecture logicielle.

Le cours ne déclare pas de bloc optionnel : son public est celui du titre, et lui seul.

## Prérequis

- Notions de base d'UML : savoir lire un diagramme de cas d'utilisation, de classes et de séquence. Le cours les rappelle au moment où il s'en sert.
- Avoir déjà construit des personas, des parcours ou des user stories, par exemple dans un module d'UX, est un atout ; ce n'est pas exigé, le cours rappelle l'essentiel.
- Aucune compétence graphique n'est requise : on dessine des boîtes et des flèches.
- Disposer d'un ordinateur portable avec un navigateur récent.
- Lire le Readme du cours avant la session.

## Objectifs pédagogiques

À la fin de ces deux jours, l'apprenant·e sait :

1. Expliquer ce qu'est un service, ce qui le distingue d'un produit, et pourquoi une application n'en est presque toujours qu'une partie.
2. Situer le design de service par rapport à l'UX, à l'UI et à la conception logicielle, et en appliquer les principes.
3. Cartographier l'écosystème d'un service : parties prenantes, flux échangés, systèmes d'information existants.
4. Formuler la promesse d'un service et la traduire en engagements vérifiables.
5. Concevoir un parcours usager cible sur plusieurs canaux et en identifier les moments de vérité.
6. Construire un service blueprint, de ce que voit l'usager jusqu'aux processus support, y repérer les points de rupture et le tester par une marche à blanc.
7. Tirer d'un blueprint les éléments de conception d'une application : acteurs, cas d'utilisation, modules, objets du domaine et leur cycle de vie, séquences d'interaction.
8. Transformer les engagements du service en niveaux de service mesurables et en exigences non fonctionnelles : sécurité, données personnelles, accessibilité, sobriété.

## Contribution au bloc

Le module travaille les compétences suivantes du référentiel RNCP37873 :

**BC02, Concevoir et développer une application sécurisée organisée en couches**

- Analyser les besoins et maquetter une application
- Définir l'architecture logicielle d'une application

**BC01, Développer une application sécurisée**

- Contribuer à la gestion d'un projet informatique

Le module apporte à ces compétences l'écosystème, le parcours cible, le service blueprint et les cas d'utilisation pour l'analyse des besoins ; le découpage en modules, le domaine, les séquences et les exigences non fonctionnelles pour l'architecture ; le travail en équipe, le cadrage avec un commanditaire, la priorisation et la restitution pour la gestion de projet.

Le cours ne visant pas de bloc optionnel, ces compétences relèvent des blocs obligatoires du titre.

## Programme

Chaque journée se déroule de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les tableaux donnent, pour chaque phase, son heure de début et de fin.

### Jour 1, Penser et cartographier un service

| Horaire | Séquence | Durée |
|---|---|---|
| 9h00 à 9h20 | Ouverture : tour de table, présentation du module, du fil rouge et des exemples | 20 min |
| 9h20 à 10h00 | Qu'est-ce qu'un service ? Le design de service | 40 min |
| 10h00 à 10h30 | L'écosystème du service, avec l'exercice 1 | 30 min |
| 10h30 à 10h45 | Pause | 15 min |
| 10h45 à 11h30 | La promesse du service, le parcours et ses moments de vérité, avec l'exercice 2 | 45 min |
| 11h30 à 12h30 | Le service blueprint, avec l'exercice 3 | 1 h |
| 12h30 à 13h30 | Déjeuner | 1 h |
| 13h30 à 13h40 | Lancement de l'atelier : équipes, briefs, rôles | 10 min |
| 13h40 à 14h00 | Étape 1, S'approprier le brief, interroger le commanditaire | 20 min |
| 14h00 à 14h20 | Étape 2, L'écosystème du service | 20 min |
| 14h20 à 14h45 | Étape 3, Le parcours actuel et ses ruptures | 25 min |
| 14h45 à 15h00 | Étape 4, La promesse et les engagements | 15 min |
| 15h00 à 15h10 | Pause | 10 min |
| 15h10 à 15h30 | Étape 5, Le parcours cible et ses moments de vérité | 20 min |
| 15h30 à 16h05 | Étape 6, Le blueprint du service cible | 35 min |
| 16h05 à 16h15 | Préparation de la restitution | 10 min |
| 16h15 à 17h00 | Restitution : chaque équipe présente, le groupe fait ses retours | 45 min |

### Jour 2, Du blueprint à l'application

| Horaire | Séquence | Durée |
|---|---|---|
| 9h00 à 9h10 | Rappel de la veille | 10 min |
| 9h10 à 9h35 | Ce que le blueprint dit au concepteur ; acteurs, cas d'utilisation et capacités, avec l'exercice 1 | 25 min |
| 9h35 à 9h55 | Découper par capacités ; le domaine et le cycle de vie | 20 min |
| 9h55 à 10h05 | Un moment de vérité en diagramme de séquence | 10 min |
| 10h05 à 10h30 | Des engagements aux niveaux de service, avec l'exercice 2 ; tester le service avant de le coder | 25 min |
| 10h30 à 10h45 | Pause | 15 min |
| 10h45 à 10h55 | Lancement de l'atelier : nouveaux rôles, binômes | 10 min |
| 10h55 à 11h25 | Étape 7, Retours d'hier et marche à blanc | 30 min |
| 11h25 à 12h30 | Étape 8, En binômes : cas d'utilisation et modules, domaine et cycle de vie | 1 h 05 |
| 12h30 à 13h30 | Déjeuner | 1 h |
| 13h30 à 13h40 | Mise en commun des deux binômes | 10 min |
| 13h40 à 14h30 | Étape 9, En binômes : séquence d'un moment de vérité, niveaux de service | 50 min |
| 14h30 à 15h10 | Étape 10, Ensemble : le dossier de conception | 40 min |
| 15h10 à 15h20 | Pause | 10 min |
| 15h20 à 15h50 | Préparation de la soutenance, avec une répétition complète | 30 min |
| 15h50 à 17h00 | Soutenance et bilan | 1 h 10 |

## Méthodes pédagogiques

Le cours alterne **apports théoriques** et **atelier en équipe** sur un fil rouge. Chaque équipe de trois ou quatre personnes choisit un brief le premier jour et le garde jusqu'à la soutenance ; chaque étape de l'atelier part des livrables de la précédente. Un formateur ou une formatrice anime la formation, sur place ou à distance selon le mode retenu.

- **Trois cas de bout en bout.** Le cours montre la démarche sur **Lucioles**, réseau de cinq librairies indépendantes ; les exercices portent sur la **restauration scolaire** d'une commune ; les équipes l'appliquent à leur **brief**.
- **Pédagogie active.** Les apprenant·e·s produisent un écosystème, un parcours actuel et ses ruptures, une promesse et des engagements, un parcours cible, un service blueprint, des cas d'utilisation, des modules, un domaine, un diagramme de séquence, des niveaux de service et une matrice de traçabilité.
- **Le formateur joue le commanditaire.** Pendant les étapes 1 et 2 du jour 1, il passe dans chaque équipe pour un entretien de cinq minutes ; les équipes préparent leurs questions et confrontent les affirmations du commanditaire aux observations du brief.
- **Rôles tournants.** Facilitateur·rice, gardien·ne du temps, scribe et porte-parole changent de main le deuxième jour ; chaque membre de l'équipe prend la parole à la soutenance.
- **Restitution quotidienne.** Le jour 1, la restitution est formative ; le jour 2, la soutenance est évaluée. Les retours portent sur le travail, jamais sur les personnes.
- **Marche à blanc.** Le blueprint est éprouvé sur table, rôle par rôle, avant d'être corrigé et avant toute conception logicielle.
- **Présentiel et distance.** La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. À distance, les tableaux blancs partagés, une salle de sous-groupe par équipe, le passage du commanditaire de salle en salle, la marche à blanc et les soutenances en partage d'écran remplacent le mur et les îlots.

## Moyens

| Moyen | Détail |
|---|---|
| Mode de déroulement | Présentiel, distanciel ou mixte, selon le choix retenu pour la session |
| Organisation de la salle | Disposition en îlots, un par équipe, chacun près d'un mur ou d'un tableau |
| Supports papier | Post-its de cinq couleurs et post-its rouges, feutres, grandes feuilles A1 ou A2, ruban adhésif de couleur |
| Gabarits | B.1 écosystème, B.3 parcours et B.4 blueprint imprimés en A3 ; B.6 marche à blanc, B.9 niveaux de service et B.10 retours imprimés en A4 ; une grille B.11 par équipe |
| Animation | Fiches commanditaire imprimées, figurines ou pions pour les marches à blanc, minuteur projeté |
| Outils numériques | Navigateur récent ; Mermaid pour les diagrammes rendus par GitHub ; Excalidraw, Miro ou FigJam pour les cartographies ; PlantUML ou draw.io pour les diagrammes UML ; un dépôt Git d'équipe en Markdown pour le dossier de conception |
| Encadrement | Un formateur ou une formatrice, sur place ou à distance selon le mode retenu |
| À distance | Tableaux blancs partagés, une salle de sous-groupe par équipe, partage d'écran pour la marche à blanc et les soutenances, minuteur visible dans la visioconférence |

## Modalités d'évaluation

**Jour 1, restitution formative.** Chaque équipe dispose de cinq minutes de présentation et de trois minutes de retours. Le groupe et le formateur utilisent la grille "j'ai aimé / je me demande / je propose" de l'annexe B. Cette restitution ne note pas : elle fait progresser et alimente le travail du lendemain.

**Jour 2, soutenance évaluée.** Chaque équipe dispose de huit minutes de présentation et de quatre minutes de questions ; chaque membre de l'équipe prend la parole. Le formateur évalue avec la grille B.11, dont chaque critère est noté de 0 à 3 :

| # | Critère | Compétence principale |
|---|---|---|
| 1 | Compréhension du besoin | Analyser les besoins et maquetter une application |
| 2 | Écosystème | Analyser les besoins et maquetter une application |
| 3 | Promesse et engagements | Analyser les besoins et maquetter une application |
| 4 | Parcours cible | Analyser les besoins et maquetter une application |
| 5 | Blueprint | Analyser les besoins et maquetter une application |
| 6 | Du blueprint à l'application | Définir l'architecture logicielle d'une application |
| 7 | Domaine et cycle de vie | Définir l'architecture logicielle d'une application |
| 8 | Moment de vérité en séquence | Définir l'architecture logicielle d'une application |
| 9 | Niveaux de service et exigences | Définir l'architecture logicielle d'une application |
| 10 | Soutenance | Contribuer à la gestion d'un projet informatique, avec le travail d'équipe |

Les livrables de l'atelier, écosystème, parcours, blueprint, cas d'utilisation, modules, domaine, séquence, niveaux de service, matrice de traçabilité et journal de conception, constituent le dossier de conception et alimentent le dossier de projet.

À l'examen du titre, les compétences visées sont évaluées à partir du **dossier de projet**, de sa **présentation au jury** et d'un **entretien technique**. Le questionnaire professionnel porte notamment sur une documentation technique rédigée en anglais.

## Accessibilité

Les supports du cours sont des fichiers Markdown publiés dans le dépôt public ; ils se lisent dans un navigateur récent. Les cartographies peuvent se faire sur papier, avec des post-its, de grandes feuilles ou un mur, ou sur un tableau blanc partagé ; Excalidraw fonctionne sans compte. Les diagrammes UML peuvent être dessinés à la main, écrits en Mermaid ou en PlantUML. Aucune compétence graphique n'est requise.

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. À distance, le dispositif prévoit des tableaux blancs partagés, une salle de sous-groupe par équipe, le partage d'écran pour la marche à blanc et les soutenances, et un minuteur visible dans la visioconférence.

## Ressources

Le cours se suit dans l'ordre : chaque atelier s'appuie sur le chapitre qui le précède et sur les livrables de l'étape d'avant.

- **Chapitre Penser et cartographier un service** (jour 1, matin, 3 h 15). Il définit le service et le distingue du produit, situe le design de service par rapport à l'UX, à l'UI et à la conception logicielle, puis déroule l'écosystème, la promesse et les engagements, le parcours cible et ses moments de vérité, enfin le service blueprint. Trois exercices sur la restauration scolaire ponctuent la matinée. Portée pédagogique : il porte les objectifs 1 à 5 et la construction du blueprint de l'objectif 6, en donnant les notions et les méthodes que ces objectifs décrivent, puis en les faisant appliquer par les exercices 1 à 3 ; la marche à blanc prévue par l'objectif 6 est conduite le jour 2.

- **Atelier Cartographier le service** (jour 1, après-midi, 2 h 45 d'atelier et 45 min de restitution). Les équipes s'approprient un brief, interrogent le commanditaire, cartographient l'écosystème, le parcours actuel et ses ruptures, formulent la promesse et les engagements, dessinent le parcours cible et construisent le blueprint. La journée se termine par une restitution formative. Portée pédagogique : il fait appliquer les objectifs 3, 4, 5 et 6 au brief de chaque équipe et prépare l'objectif 7, en fournissant les acteurs, les parcours et le blueprint dont le jour 2 tire la conception.

- **Chapitre Du blueprint à l'application** (jour 2, matin, 1 h 30). Il lit le blueprint comme une spécification : acteurs, cas d'utilisation et capacités, découpage en modules, objets du domaine et cycle de vie, séquence d'un moment de vérité, niveaux de service et exigences non fonctionnelles. Il montre aussi comment tester un service avant de le coder. Portée pédagogique : il porte les objectifs 7 et 8, et prolonge l'objectif 6 par la marche à blanc et le test du service.

- **Atelier Concevoir et soutenir** (jour 2, 3 h 35 d'atelier et 1 h 10 de soutenance et de bilan). Les équipes révisent leur blueprint par une marche à blanc, en tirent les cas d'utilisation, les modules, le domaine et le cycle de vie, détaillent un moment de vérité en séquence, traduisent leurs engagements en niveaux de service et assemblent un dossier de conception traçable. Elles le soutiennent devant le groupe. Portée pédagogique : il fait appliquer les objectifs 7 et 8, et mobilise l'objectif 6 par la révision du blueprint ; il contribue aussi à la compétence de gestion de projet par le travail en équipe, la répartition des rôles et la soutenance.

- **Annexe A, Briefs projets** (jour 1 et jour 2). Quatre briefs de services, l'intégration d'alternant·e·s, les signalements dans l'espace public, la location de vélos électriques et le portage de repas à domicile, avec leur contexte, leurs observations, leurs systèmes existants et leurs contraintes. Chaque équipe en choisit un et le garde jusqu'à la soutenance. Portée pédagogique : elle fournit la matière des objectifs 3 à 8 ; les observations nourrissent l'écosystème, le parcours actuel et ses ruptures, tandis que les contraintes et les systèmes existants nourrissent la conception de l'application.

- **Annexe B, Modèles et canevas** (jour 1 et jour 2). Les gabarits des livrables, écosystème, promesse et engagements, parcours, blueprint, marche à blanc, traçabilité, capacités et modules, niveaux de service et journal de conception, ainsi que les grilles de retours et d'évaluation. Ils donnent à chaque étape sa forme attendue. Portée pédagogique : elle soutient les objectifs 3 à 8 en fournissant le canevas de chaque livrable, et rend l'évaluation explicite par la grille B.11, utilisée pour la soutenance.

- **Annexe C, Glossaire et ressources** (jour 1 et jour 2). Un glossaire français-anglais des notions du cours, des références pour approfondir et une liste d'outils. Le glossaire donne aussi les équivalents utiles au questionnaire professionnel en anglais. Portée pédagogique : elle soutient l'ensemble des objectifs 1 à 8 en fixant le vocabulaire du cours, avec un appui particulier sur les objectifs 1, 2, 7 et 8, qui reposent sur des notions dont elle donne l'équivalent anglais et les sources.

### Pour aller plus loin

- G. Lynn Shostack, *Designing Services That Deliver*, Harvard Business Review, 1984 : https://hbr.org/1984/01/designing-services-that-deliver
- Mary Jo Bitner, Amy Ostrom et Felicia Morgan, *Service Blueprinting: A Practical Technique for Service Innovation*, California Management Review, 2008.
- Marc Stickdorn, Markus Hormess, Adam Lawrence et Jakob Schneider, *This Is Service Design Doing*, O'Reilly, 2018 ; méthodes en accès libre : https://www.thisisservicedesigndoing.com/
- Jan Carlzon, *Renversons la pyramide ! Pour une nouvelle répartition des rôles dans l'entreprise*, InterÉditions, 1986.
- Design Council, *The Double Diamond* : https://www.designcouncil.org.uk/our-resources/the-double-diamond/
- Google, *Site Reliability Engineering*, chapitre *Service Level Objectives* : https://sre.google/sre-book/service-level-objectives/
- Martin Fowler, *Bounded Context* : https://martinfowler.com/bliki/BoundedContext.html et *Conway's Law* : https://martinfowler.com/bliki/ConwaysLaw.html
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003.
- CNIL, *Guide RGPD du développeur* : https://www.cnil.fr/fr/guide-rgpd-du-developpeur
- Référentiel général d'amélioration de l'accessibilité (RGAA) : https://accessibilite.numerique.gouv.fr/ et référentiel général d'écoconception de services numériques (RGESN) : https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/
- Outils : Mermaid, https://mermaid.js.org/ ; PlantUML, https://plantuml.com/fr/ ; draw.io, https://app.diagrams.net/ ; Excalidraw, https://excalidraw.com

## Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.1.2.
- Référentiel RNCP consulté le 7 décembre 2026 : [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/).
