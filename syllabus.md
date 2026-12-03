# Conception et design de service

## Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Conception et design de service |
| Titre professionnel visé | Concepteur développeur d'applications (CDA) — RNCP37873 |
| Fiche France Compétences | <https://www.francecompetences.fr/recherche/rncp/37873/> |
| Blocs optionnels visés | Aucun : le cours ne déclare pas de bloc optionnel |
| Durée | 2 jours, soit 14 heures |
| Format | Présentiel en îlots ; adaptation à distance possible |
| Effectif conseillé | 12 à 16 personnes, en équipes de 3 ou 4 ; jusqu'à 5 équipes |
| Évaluation | Restitution formative le jour 1 ; soutenance évaluée le jour 2 |
| Supports | Dépôt public du cours : <https://github.com/DiginamicAcademy/Conception-design-de-service> |

## Public visé

Apprenant·e·s du titre professionnel **Concepteur développeur d'applications (CDA), RNCP37873**. Le module s'adresse à des concepteur·rice·s développeur·se·s d'applications, pas à des designers : il ne forme pas des designers de service en deux jours, mais donne les moyens de concevoir un service — et pas seulement une application — avant d'en tirer l'architecture logicielle.

Le cours ne déclare pas de bloc optionnel : son public est celui du titre, et lui seul.

## Prérequis

- Notions de base d'UML : savoir lire un diagramme de cas d'utilisation, de classes et de séquence. Le cours les rappelle au moment où il s'en sert.
- Avoir déjà construit des personas, des parcours ou des user stories, par exemple dans un module d'UX, est un atout ; ce n'est pas exigé, le cours rappelle l'essentiel.
- Aucune compétence graphique n'est requise : on dessine des boîtes et des flèches.
- Disposer d'un ordinateur portable avec un navigateur récent.
- Lire le `Readme` du cours avant la session.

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

Le module travaille les compétences suivantes du référentiel RNCP37873, déclarées dans `RNCP.yaml` :

**BC02 — Concevoir et développer une application sécurisée organisée en couches**

- Analyser les besoins et maquetter une application
- Définir l'architecture logicielle d'une application

**BC01 — Développer une application sécurisée**

- Contribuer à la gestion d'un projet informatique

Le module apporte à ces compétences l'écosystème, le parcours cible, le service blueprint et les cas d'utilisation pour l'analyse des besoins ; le découpage en modules, le domaine, les séquences et les exigences non fonctionnelles pour l'architecture ; le travail en équipe, le cadrage avec un commanditaire, la priorisation et la restitution pour la gestion de projet.

## Programme

Les horaires sont indicatifs : ce sont les durées qui comptent.

### Jour 1 — Penser et cartographier un service

| Horaire | Séquence | Durée |
|---|---|---|
| 09:00 – 09:20 | Ouverture : tour de table, présentation du module, du fil rouge et des exemples | 20 min |
| 09:20 – 10:00 | Qu'est-ce qu'un service ? Le design de service | 40 min |
| 10:00 – 10:30 | L'écosystème du service, avec l'exercice 1 | 30 min |
| 10:30 – 10:45 | Pause | 15 min |
| 10:45 – 11:30 | La promesse du service, le parcours et ses moments de vérité, avec l'exercice 2 | 45 min |
| 11:30 – 12:30 | Le service blueprint, avec l'exercice 3 | 60 min |
| 12:30 – 13:30 | Déjeuner | 60 min |
| 13:30 – 13:40 | Lancement de l'atelier : équipes, briefs, rôles | 10 min |
| 13:40 – 14:00 | Étape 1 — S'approprier le brief, interroger le commanditaire | 20 min |
| 14:00 – 14:20 | Étape 2 — L'écosystème du service | 20 min |
| 14:20 – 14:45 | Étape 3 — Le parcours actuel et ses ruptures | 25 min |
| 14:45 – 15:00 | Étape 4 — La promesse et les engagements | 15 min |
| 15:00 – 15:10 | Pause | 10 min |
| 15:10 – 15:30 | Étape 5 — Le parcours cible et ses moments de vérité | 20 min |
| 15:30 – 16:05 | Étape 6 — Le blueprint du service cible | 35 min |
| 16:05 – 16:15 | Préparation de la restitution | 10 min |
| 16:15 – 17:00 | Restitution : chaque équipe présente, le groupe fait ses retours | 45 min |

### Jour 2 — Du blueprint à l'application

| Horaire | Séquence | Durée |
|---|---|---|
| 09:00 – 09:10 | Rappel de la veille | 10 min |
| 09:10 – 09:35 | Ce que le blueprint dit au concepteur ; acteurs, cas d'utilisation et capacités, avec l'exercice 1 | 25 min |
| 09:35 – 09:55 | Découper par capacités ; le domaine et le cycle de vie | 20 min |
| 09:55 – 10:05 | Un moment de vérité en diagramme de séquence | 10 min |
| 10:05 – 10:30 | Des engagements aux niveaux de service, avec l'exercice 2 ; tester le service avant de le coder | 25 min |
| 10:30 – 10:45 | Pause | 15 min |
| 10:45 – 10:55 | Lancement de l'atelier : nouveaux rôles, binômes | 10 min |
| 10:55 – 11:25 | Étape 7 — Retours d'hier et marche à blanc | 30 min |
| 11:25 – 12:30 | Étape 8 — En binômes : cas d'utilisation et modules, domaine et cycle de vie | 1 h 05 |
| 12:30 – 13:30 | Déjeuner | 60 min |
| 13:30 – 13:40 | Mise en commun des deux binômes | 10 min |
| 13:40 – 14:30 | Étape 9 — En binômes : séquence d'un moment de vérité, niveaux de service | 50 min |
| 14:30 – 15:10 | Étape 10 — Ensemble : le dossier de conception | 40 min |
| 15:10 – 15:20 | Pause | 10 min |
| 15:20 – 15:50 | Préparation de la soutenance, avec une répétition complète | 30 min |
| 15:50 – 17:00 | Soutenance et bilan | 1 h 10 |

## Méthodes pédagogiques

Le cours alterne **apports théoriques** et **atelier en équipe** sur un fil rouge. Chaque équipe de trois ou quatre personnes choisit un brief le premier jour et le garde jusqu'à la soutenance ; chaque étape de l'atelier part des livrables de la précédente.

- **Trois cas de bout en bout.** Le cours montre la démarche sur **Lucioles**, réseau de cinq librairies indépendantes ; les exercices portent sur la **restauration scolaire** d'une commune ; les équipes l'appliquent à leur **brief**.
- **Pédagogie active.** Les apprenant·e·s produisent un écosystème, un parcours actuel et ses ruptures, une promesse et des engagements, un parcours cible, un service blueprint, des cas d'utilisation, des modules, un domaine, un diagramme de séquence, des niveaux de service et une matrice de traçabilité.
- **Le formateur joue le commanditaire.** Pendant les étapes 1 et 2 du jour 1, il passe dans chaque équipe pour un entretien de cinq minutes ; les équipes préparent leurs questions et confrontent les affirmations du commanditaire aux observations du brief.
- **Rôles tournants.** Facilitateur·rice, gardien·ne du temps, scribe et porte-parole changent de main le deuxième jour ; chaque membre de l'équipe prend la parole à la soutenance.
- **Restitution quotidienne.** Le jour 1, la restitution est formative ; le jour 2, la soutenance est évaluée. Les retours portent sur le travail, jamais sur les personnes.
- **Marche à blanc.** Le blueprint est éprouvé sur table, rôle par rôle, avant d'être corrigé et avant toute conception logicielle.
- **À distance.** Tableaux blancs partagés, une salle de sous-groupe par équipe, commanditaire passant de salle en salle, marche à blanc et soutenances en partage d'écran.

## Moyens

| Moyen | Détail |
|---|---|
| Organisation de la salle | Disposition en îlots, un par équipe, chacun près d'un mur ou d'un tableau |
| Supports papier | Post-its de cinq couleurs et post-its rouges, feutres, grandes feuilles A1 ou A2, ruban adhésif de couleur |
| Gabarits | B.1 écosystème, B.3 parcours et B.4 blueprint imprimés en A3 ; B.6 marche à blanc, B.9 niveaux de service et B.10 retours imprimés en A4 ; une grille B.11 par équipe |
| Animation | Fiches commanditaire imprimées, figurines ou pions pour les marches à blanc, minuteur projeté |
| Outils numériques | Navigateur récent ; Mermaid pour les diagrammes rendus par GitHub ; Excalidraw, Miro ou FigJam pour les cartographies ; PlantUML ou draw.io pour les diagrammes UML ; un dépôt Git d'équipe en Markdown pour le dossier de conception |
| Encadrement | Un formateur, appuyé par le guide d'animation et les repères de correction des briefs |

## Modalités d'évaluation

**Jour 1 — restitution formative.** Chaque équipe dispose de cinq minutes de présentation et de trois minutes de retours. Le groupe et le formateur utilisent la grille « j'ai aimé / je me demande / je propose » de l'annexe B. Cette restitution ne note pas : elle fait progresser et alimente le travail du lendemain.

**Jour 2 — soutenance évaluée.** Chaque équipe dispose de huit minutes de présentation et de quatre minutes de questions ; chaque membre de l'équipe prend la parole. Le formateur évalue avec la grille B.11, dont chaque critère est noté de 0 à 3 :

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
| 10 | Soutenance et travail d'équipe | Contribuer à la gestion d'un projet informatique |

Les livrables de l'atelier — écosystème, parcours, blueprint, cas d'utilisation, modules, domaine, séquence, niveaux de service, matrice de traçabilité et journal de conception — constituent le dossier de conception et alimentent le dossier de projet.

À l'examen du titre, les compétences visées sont évaluées à partir du **dossier de projet**, de sa **présentation au jury** et d'un **entretien technique**. Le questionnaire professionnel porte notamment sur une documentation technique rédigée en anglais.

## Accessibilité

Les supports du cours sont des fichiers Markdown publiés dans le dépôt public ; ils se lisent dans un navigateur récent. Les cartographies peuvent se faire sur papier — post-its, grandes feuilles, mur — ou sur un tableau blanc partagé ; Excalidraw fonctionne sans compte. Les diagrammes UML peuvent être dessinés à la main, écrits en Mermaid ou en PlantUML. Aucune compétence graphique n'est requise.

À distance, le guide d'animation prévoit des tableaux blancs partagés, une salle de sous-groupe par équipe, le partage d'écran pour la marche à blanc et les soutenances, et un minuteur visible dans la visioconférence.

## Ressources

- Le cours et ses annexes : `Readme.md`, chapitres 01 à 04, annexes A (briefs), B (modèles et canevas) et C (glossaire et ressources), dans le dépôt public.
- G. Lynn Shostack, [*Designing Services That Deliver*](https://hbr.org/1984/01/designing-services-that-deliver), Harvard Business Review, 1984.
- Mary Jo Bitner, Amy Ostrom et Felicia Morgan, *Service Blueprinting: A Practical Technique for Service Innovation*, California Management Review, 2008.
- Marc Stickdorn, Markus Hormess, Adam Lawrence et Jakob Schneider, *This Is Service Design Doing*, O'Reilly, 2018 ; [méthodes en accès libre](https://www.thisisservicedesigndoing.com/).
- Jan Carlzon, *Renversons la pyramide ! Pour une nouvelle répartition des rôles dans l'entreprise*, InterÉditions, 1986.
- [Design Council — The Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/).
- Google, *Site Reliability Engineering*, chapitre [*Service Level Objectives*](https://sre.google/sre-book/service-level-objectives/).
- Martin Fowler, [*Bounded Context*](https://martinfowler.com/bliki/BoundedContext.html) et [*Conway's Law*](https://martinfowler.com/bliki/ConwaysLaw.html).
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003.
- CNIL, [*Guide RGPD du développeur*](https://www.cnil.fr/fr/guide-rgpd-du-developpeur).
- [Référentiel général d'amélioration de l'accessibilité (RGAA)](https://accessibilite.numerique.gouv.fr/) et [Référentiel général d'écoconception de services numériques (RGESN)](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/).
- Outils : [Mermaid](https://mermaid.js.org/), [PlantUML](https://plantuml.com/fr/), [draw.io](https://app.diagrams.net/), [Excalidraw](https://excalidraw.com).

## Mise à jour

Documents générés à partir de la version **v1.1.0** du cours *Conception et design de service* (<https://github.com/DiginamicAcademy/Conception-design-de-service>), conformément à `AGENTS.md`. Dernière mise à jour : **3 décembre 2026**. Les compétences RNCP sont relevées sur la fiche France Compétences [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/).
