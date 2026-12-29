---
title: "Lakehouse ou Warehouse dans Microsoft Fabric : comment choisir, et quand utiliser les deux"
slug: "fabric-lakehouse-or-warehouse"
lang: "fr"
date: "2026-12-24"
summary: "Fabric propose deux stockages de données qui se ressemblent presque à l'identique dans l'éditeur SQL — un lakehouse et un warehouse — et tous deux conservent leurs données sous forme de tables Delta dans OneLake. Le choix ne porte pas sur l'endroit où vivent les données ; il porte sur qui écrit les transformations, sur le besoin de transactions multi-tables, et sur la forme des données à l'arrivée. Trois questions tranchent, et la réponse honnête pour beaucoup d'équipes de programmes est : les deux."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Lakehouse", "Warehouse", "Delta Lake", "OneLake"]
sources: [{"title": "Warehouse and Lakehouse: A Decision Guide - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse"}]
published: true
review_ok: []
---

La partie 3 a construit le lakehouse : les fichiers deviennent des tables Delta, le point de terminaison SQL permet aux analystes de les interroger, et les couches médaillon séparent les données brutes, nettoyées et prêtes pour le métier. Tôt ou tard, une équipe de programme bute sur la question que la partie 3 avait reportée, en général au moment précis où quelqu'un s'apprête à créer un nouvel élément et que Fabric propose deux choix aux noms très proches. Un lakehouse et un warehouse stockent tous deux leurs données au format Delta Lake dans OneLake, partagent le même moteur SQL, et permettent tous deux d'interroger avec SQL — alors lequel choisir ?

La réponse courte est que le choix ne porte pas sur l'endroit où vivent les données. Il porte sur qui écrit les transformations, sur le besoin de transactions multi-tables, et sur la forme des données à l'arrivée. Répondez bien à ces trois questions et le choix est en général évident. Répondez mal et vous passerez le projet à lutter contre l'outil choisi — à écrire du Spark dans un warehouse, ou à tenter de faire passer des transactions par un point de terminaison en lecture seule.

## Les deux candidats, en un paragraphe chacun

Le **warehouse** est un entrepôt de données relationnel d'échelle entreprise, construit sur un fond de lac de données, développé principalement en T-SQL ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse)). Il stocke les données dans OneLake au format ouvert Delta, offre des transactions ACID multi-tables complètes, des vues, des fonctions et des procédures stockées via le moteur SQL, et gère sa propre charge de travail sans aucun réglage de calcul ou de stockage à configurer. Il ingère les données par la commande `COPY INTO`, les pipelines, les dataflows et les requêtes inter-bases, et il peut exécuter des requêtes inter-bases entre warehouses et lakehouses sans aucune duplication de données.

Le **lakehouse** est une plateforme d'architecture de données pour stocker, gérer et analyser des données structurées et non structurées en un seul endroit ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse)). Il combine l'évolutivité d'un lac de données avec les capacités d'interrogation d'un entrepôt : Delta Lake lui donne des transactions ACID, l'application du schéma et le voyage dans le temps, les raccourcis dans OneLake donnent un accès en direct aux données externes sans les copier, et il prend en charge à la fois Apache Spark et SQL — les ingénieurs de données travaillent dans des notebooks pendant que les analystes interrogent les mêmes tables en T-SQL via le point de terminaison d'analyse SQL généré automatiquement, en lecture seule.

Remarquez ce que les deux descriptions partagent : le format Delta, OneLake, SQL. Les données sont du même type, dans le même lac. C'est pourquoi le choix semble déroutant, et aussi pourquoi il est réversible d'une façon que la plupart des choix de plateforme ne sont pas — les mêmes tables Delta peuvent être lues des deux côtés, et une équipe qui en choisit un peut ajouter l'autre plus tard sans rien migrer.

## Trois questions qui tranchent

Le guide de décision de Microsoft Learn réduit le choix à trois questions, et il vaut la peine d'y répondre dans l'ordre, honnêtement, avant de créer quoi que ce soit.

**1. Comment voulez-vous développer ?** Si la logique de transformation sera écrite en Apache Spark — Python, Scala, Spark SQL ou R — utilisez un lakehouse. Si elle sera écrite en T-SQL, utilisez un warehouse. C'est la question qui compte le plus pour une petite équipe, parce que c'est en réalité une question sur les personnes qui composent l'équipe. Une équipe dont la compétence la plus forte est SQL écrira des transformations meilleures et plus sûres dans un éditeur de warehouse que dans un notebook qu'elle n'aime pas ouvrir. Une équipe avec un ingénieur de données qui pense en PySpark fera le même travail plus vite, et avec moins de contournements, dans un lakehouse. Choisissez l'outil dans lequel vos gens pensent déjà ; la plateforme ne leur apprendra pas un nouveau langage sous la pression d'un délai.

**2. Avez-vous besoin de transactions multi-tables ?** Si une écriture doit mettre à jour plusieurs tables ensemble — tout aboutit, ou rien n'aboutit — utilisez un warehouse. Sinon, utilisez un lakehouse. C'est la question que la plupart des équipes sautent, et c'est celle qui mord plus tard. Le cas classique en programme est un chargement mensuel qui remplace en même temps une table d'indicateurs et sa table d'audit : si la première table se met à jour et que la seconde échoue, le rapport et sa piste d'audit se contredisent, et personne ne peut dire lequel a raison. Un warehouse vous donne cette garantie du tout-ou-rien entre tables, en T-SQL. Un lakehouse vous donne des transactions ACID sur une seule table Delta, pas sur plusieurs. Si vos chargements touchent une table à la fois, cela suffit. Sinon, non — et aucun code soigné en Spark ne reproduit une vraie transaction multi-tables.

**3. Quel type de données analysez-vous ?** Des données non structurées et structurées ensemble — ou vous ne savez pas encore — utilisez un lakehouse. Des données structurées seulement, utilisez un warehouse. Les données de programme sont rarement structurées seulement : un export d'enquête arrive en CSV, les photos de terrain en images, les notes d'entretien en texte, le raster satellitaire en autre chose encore, et les tables relationnelles propres n'apparaissent qu'après le nettoyage. Un lakehouse contient tout cela au même endroit, dans Files et dans Tables, et la partie désordonnée peut rester désordonnée jusqu'à son nettoyage. Un warehouse s'attend à ce que les données arrivent dans une forme qu'il peut modéliser. Si vous connaissez déjà la forme — propre, relationnelle, stable — les outils de modélisation du warehouse sont la récompense. Sinon, c'est la tolérance du lakehouse.

Trois réponses qui pointent dans la même direction, c'est une décision. Des réponses mitigées sont aussi une information : elles signifient en général que le travail se divise en deux étapes, et c'est là qu'intervient le modèle « utiliser les deux », ci-dessous.

## La comparaison qui compte vraiment

La comparaison complète du guide de Learn est longue, mais les lignes qui changent une décision sont celles-ci :

|  | Warehouse | Point de terminaison SQL du lakehouse |
| --- | --- | --- |
| **Capacités principales** | Entreposage complet conforme ACID, avec prise en charge des transactions multi-tables en T-SQL | Point de terminaison d'analyse SQL généré par le système, en lecture seule, pour l'interrogation et la diffusion en T-SQL |
| **Profil des développeurs** | Développeurs SQL ou développeurs citoyens | Ingénieurs de données ou développeurs SQL |
| **Chargement des données** | T-SQL (`COPY INTO`, `INSERT`, `CREATE TABLE AS SELECT`), pipelines, dataflows | Apache Spark, pipelines, dataflows, raccourcis |
| **Tables Delta** | Lit et écrit les tables Delta | Lit seulement les tables Delta |
| **Capacités T-SQL** | DQL, DML et DDL complets, avec prise en charge complète des transactions | DQL complet, pas de DML, DDL limitée comme les vues SQL et les fonctions table |
| **Cas d'usage recommandé** | Entreposage d'entreprise ou de département ; analyse structurée en T-SQL avec tables, vues, procédures et fonctions | Exploration et interrogation des tables Delta du lakehouse ; zone de transit et d'archivage ; architecture médaillon ; association avec un warehouse pour l'analytique d'entreprise |

Deux lignes méritent qu'on s'y arrête, parce que c'est là que vit la confusion. D'abord, le point de terminaison SQL du lakehouse et un warehouse se ressemblent dans l'éditeur SQL — même fenêtre de requête, mêmes tables — mais le point de terminaison est en lecture seule. Il ne prend pas en charge `INSERT`, `UPDATE` ni `DELETE` sur les tables du lakehouse, et sa surface T-SQL se limite aux vues, aux fonctions table et aux requêtes. Une équipe qui construit un processus de reporting en supposant qu'il peut écrire en retour par le point de terminaison découvre la limite au pire moment : quand le processus est terminé et que l'écriture échoue. Ensuite, un warehouse lit *et écrit* les tables Delta, donc les utilisateurs de Spark peuvent aussi lire les tables du warehouse. Les deux stockages ne sont pas des boîtes scellées ; ce sont deux moteurs sur le même lac.

## Quand la réponse est : les deux

Pour beaucoup d'équipes de programmes, la réponse honnête n'est ni l'un ni l'autre — c'est un lakehouse d'abord, et un warehouse là où le travail SQL en a besoin. Le guide de Learn le dit d'ailleurs : un des usages recommandés du point de terminaison du lakehouse est « l'association avec un warehouse pour l'analytique d'entreprise ». Le modèle ressemble à ceci : on fait atterrir et on nettoie dans le lakehouse, où arrivent les données désordonnées et où Spark fait le gros du travail — bronze et argent dans les couches médaillon de la partie 3 — puis on expose les tables or affinées et prêtes pour le métier à un warehouse, où l'équipe SQL les modélise en dimensions, écrit les procédures stockées, et sert la couche de reporting gouvernée.

En termes de programme : l'export d'enquête, les photos de terrain et les fichiers bruts atterrissent dans le lakehouse ; la table nettoyée au niveau des répondants est en argent ; la table d'indicateurs — une ligne par indicateur par région par période — est en or ; et le warehouse contient la copie gouvernée que lit le rapport au bailleur, avec le chargement multi-tables qui met à jour ensemble la table d'indicateurs et sa table d'audit. Chaque stockage fait le travail pour lequel il est bon, et aucun n'est prié de faire celui de l'autre.

Une discipline fait fonctionner ce modèle, et une habitude le casse. La discipline : une seule copie de la vérité par couche. L'or existe une fois, et le warehouse le lit plutôt que d'en garder sa propre copie concurrente — les requêtes inter-bases existent précisément pour ne pas dupliquer les données. L'habitude qui casse tout : laisser le warehouse faire grandir ses propres copies fantômes de bronze et d'argent, pour que deux versions du même chiffre existent à nouveau, et que la dispute de fin de mois de la partie 1 revienne sous un autre insigne.

## Essayez vous-même : décidez en un après-midi

Pas besoin d'atelier pour faire ce choix. Dans l'espace de travail d'essai de la partie 2, avec le petit extrait de programme de la partie 3 :

1. **Répondez d'abord aux trois questions sur papier.** Qui écrit les transformations — Spark ou T-SQL ? Un chargement doit-il mettre à jour plusieurs tables ensemble ? Les données arrivent-elles structurées seulement, ou désordonnées et mixtes ? Notez les réponses ; elles constituent le compte rendu de la décision, et la prochaine personne à rejoindre l'équipe devrait pouvoir y lire pourquoi ce stockage a été choisi.
2. **Créez les deux éléments, côte à côte.** Un lakehouse et un warehouse dans le même espace de travail, à partir du même petit CSV. Chargez le CSV dans le lakehouse comme table Delta ; chargez les mêmes données dans le warehouse avec `COPY INTO` ou `CREATE TABLE AS SELECT`. Le but n'est pas de les comparer en performance — c'est de sentir la différence dans la façon dont chacun veut être utilisé.
3. **Essayez l'écriture que chacun interdit.** Dans le lakehouse, essayez de faire un `UPDATE` sur une table via le point de terminaison SQL et regardez-le refuser — c'est la limite de lecture seule, apprise en une minute au lieu d'en production. Dans le warehouse, enveloppez une mise à jour de deux tables dans une seule transaction et annulez-la ; regardez les deux tables revenir intactes. C'est la garantie que vous achetez.
4. **Essayez la requête qui traverse la frontière.** Depuis le warehouse, interrogez une table Delta du lakehouse avec une requête inter-bases. Si cela fonctionne, vous avez le modèle « les deux » en miniature : un seul lac, deux moteurs, aucune copie.
5. **Choisissez, et notez ce qui vous ferait changer d'avis.** « Nous avons choisi le lakehouse parce que les données arrivent désordonnées et qu'une personne écrit en PySpark ; nous reviendrons sur ce choix si un deuxième analyste SQL rejoint l'équipe et si le chargement mensuel exige des transactions multi-tables. » Une décision dont les conditions de retour sont écrites est une décision que l'équipe peut revoir sans tout rouvrir.

## Cinq conseils avant de vous engager

1. **Choisissez selon les compétences de l'équipe, pas selon la liste des fonctionnalités.** Le moteur le plus fort est celui que vos gens peuvent réellement faire fonctionner à 17 h, le dernier jour du mois. Un warehouse entre les mains d'une équipe Spark est un classeur ; un lakehouse entre les mains d'une équipe SQL est un atelier verrouillé.
2. **Ne confondez pas le point de terminaison SQL avec un warehouse.** Ils se ressemblent dans l'éditeur. L'un est en lecture seule, sans DML et avec une DDL limitée. Si votre processus doit écrire des données en retour en T-SQL, c'est un warehouse — construisez-en un, au lieu de découvrir la différence en production.
3. **Les transactions sont une exigence, pas une préférence.** Si un chargement doit mettre à jour plusieurs tables ensemble, dites-le avant de choisir. C'est la seule question dont la réponse ne peut pas être contournée après coup.
4. **Gardez un seul or, pas deux.** Si vous utilisez les deux stockages, les tables affinées existent une fois. Le warehouse lit l'or du lakehouse par des requêtes inter-bases ; il n'en garde pas une copie concurrente. Deux ors, c'est l'ancien patchwork qui revient.
5. **Revisitez le choix quand l'équipe change.** Un nouvel analyste SQL, un nouveau chargement multi-tables, un nouveau flux de données non structurées — n'importe lequel peut renverser la réponse. La décision n'est pas permanente, parce que les données ne bougent jamais : elles restent dans OneLake, au format Delta, lisibles des deux côtés.

Un lakehouse et un warehouse ne sont pas rivaux. Ce sont deux moteurs sur le même lac, pour deux types de travail, et les équipes qui tirent le plus de Fabric sont celles qui cessent de demander lequel est meilleur et commencent à demander quel travail chacun doit faire.

Dans la partie 5, le travail se déplace : **les pipelines** — copier et orchestrer les mouvements de données, pour que le lakehouse et le warehouse se remplissent eux-mêmes selon un calendrier, au lieu d'être remplis à la main.
