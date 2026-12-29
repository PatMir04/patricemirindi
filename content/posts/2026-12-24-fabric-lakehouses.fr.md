---
title: "Les lakehouses dans Microsoft Fabric : tables Delta, fichiers et point de terminaison SQL"
slug: "fabric-lakehouses"
lang: "fr"
date: "2026-12-24"
summary: "Un lakehouse Fabric est l'endroit où vivent réellement les données : des fichiers de toute sorte dans Fichiers, des tables Delta gérées dans Tables, et un point de terminaison SQL en lecture seule qui transforme ces tables en quelque chose qu'un analyste peut interroger — sur la même copie, sans étape d'export."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Lakehouse", "Delta Lake", "OneLake", "SQL"]
sources: [{"title": "What is a lakehouse? - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview"}, {"title": "Lakehouse end-to-end scenario: overview and architecture", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-introduction"}]
published: true
review_ok: []
---

La partie 2 a construit le conteneur — l'espace de travail, ses quatre rôles, et l'habitude d'un espace de travail par projet. Cet article porte sur ce qui va dedans : le lakehouse, l'élément qui contient les données elles-mêmes. Si l'espace de travail est le dossier partagé avec son propre verrou, le lakehouse est le classeur à l'intérieur — et c'est la pièce où la plupart des équipes de programme rencontrent Fabric concrètement pour la première fois, parce que c'est là qu'un export d'enquête cesse d'être un fichier sur l'ordinateur de quelqu'un et devient une table que toute une équipe peut interroger.

## Ce qu'est un lakehouse

Un lakehouse dans Fabric combine l'évolutivité d'un lac de données avec les capacités d'interrogation d'un entrepôt : on y stocke des données structurées et non structurées en un seul endroit, on les gère avec Delta Lake, et on les analyse à la fois avec Apache Spark et SQL — sans déplacer les données entre les systèmes ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)). Cette phrase est toute l'idée. Un lac permet de stocker n'importe quoi, à bas coût, dans n'importe quel format. Un entrepôt permet d'interroger des tables structurées en SQL. Un lakehouse fait les deux sur la même copie des données.

La conséquence pratique est celle à laquelle cette série revient sans cesse. Dans l'ancien patchwork, les données d'enquête vivaient dans un système, la copie nettoyée dans un autre, et la copie de rapportage dans un troisième — et le débat de fin de mois portait sur la copie à jour. Dans un lakehouse, il y a une seule copie, stockée une fois dans OneLake au format ouvert Delta Lake, et les outils d'ingénierie, d'entrepôt, de science et de rapportage travaillent tous sur cette même copie au lieu d'en garder chacun une.

Deux types de personnes se rencontrent dans un lakehouse, et c'est voulu. Les ingénieurs données travaillent dans des notebooks avec Spark — Python, Scala, SQL ou R — pour lire, transformer et écrire les données. Les analystes interrogent les mêmes tables en T-SQL, sans jamais ouvrir un notebook. Aucun des deux n'a besoin d'exporter quoi que ce soit pour l'autre.

## Deux zones : Tables et Fichiers

Ouvrez un lakehouse et vous voyez deux dossiers de premier niveau, et la différence entre eux est la première chose à bien apprendre, car la plupart des confusions des débuts dans Fabric viennent de données placées au mauvais endroit.

- **Tables** contient les tables Delta gérées. Une table Delta est un dossier de fichiers Parquet plus un journal de transactions — le `_delta_log` — qui enregistre chaque changement : quels fichiers ont été ajoutés, lesquels ont été retirés, quel est le schéma. Ce journal est ce qui donne les comportements d'entrepôt au-dessus du stockage en lac : transactions ACID, application du schéma, et voyage dans le temps — la possibilité d'interroger une table telle qu'elle était à une version antérieure.
- **Fichiers (Files)** contient tout le reste : CSV bruts, JSON, images, PDF, fichiers Parquet qui n'ont pas été transformés en tables. Aucun schéma n'y est appliqué, et rien dans Fichiers n'est visible du point de terminaison SQL. Fichiers est le quai de chargement ; Tables est l'entrepôt organisé.

Quand on place un fichier dans le dossier Tables, Fabric le valide automatiquement par rapport aux formats pris en charge — actuellement les tables Delta uniquement — extrait les métadonnées (noms de colonnes, types de données, compression, partitionnement) et enregistre la table dans le metastore, de sorte qu'on peut l'interroger immédiatement en Spark SQL ou en T-SQL, sans écrire de `CREATE TABLE` à la main ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)).

L'erreur classique du débutant est l'inverse : écrire des fichiers Delta dans un dossier Fichiers puis se demander pourquoi aucune table n'apparaît, ou déposer un CSV dans Tables puis se demander pourquoi SQL ne peut pas le voir. La règle est assez courte pour l'afficher au mur : **si SQL doit le lire, ce doit être une table Delta dans Tables. Si c'est un fichier brut, il vit dans Fichiers jusqu'à sa conversion.**

## Le point de terminaison SQL : une vue d'entrepôt, en lecture seule

La création d'un lakehouse génère automatiquement un point de terminaison d'analyse SQL — une surface T-SQL sur les tables Delta de Tables, sans entrepôt séparé à mettre en place ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)). On s'y connecte depuis le portail Fabric, depuis SQL Server Management Studio ou depuis Power BI, et on interroge les tables en SQL familier.

Trois limites comptent, et toutes les trois sont voulues :

1. **Il est en lecture seule et ne prend pas en charge toute la surface T-SQL d'un entrepôt.** On l'utilise pour l'exploration, le rapportage et les requêtes ponctuelles — pas pour réécrire des données. Si l'on doit modifier les données, on le fait via Spark, un pipeline ou un dataflow, et le point de terminaison voit le résultat.
2. **Seules les tables Delta y apparaissent.** Cela inclut les tables Delta atteintes via des raccourcis dans OneLake, visibles et interrogeables aux côtés des tables stockées localement. Les formats Parquet, CSV et autres ne peuvent pas être interrogés via ce point de terminaison — si vous ne voyez pas votre table, convertissez-la d'abord au format Delta.
3. **Aucun modèle sémantique par défaut n'est plus créé automatiquement.** Depuis septembre 2025, la création d'un lakehouse ne crée plus de modèle sémantique par défaut ; on crée le modèle soi-même quand on est prêt à produire des rapports sur les tables. C'est un petit changement avec un effet utile : le modèle est une décision délibérée, avec les définitions d'indicateurs écrites, plutôt que quelque chose apparu par accident.

Le point de terminaison est aussi l'endroit où les rôles d'espace de travail de la partie 2 se manifestent concrètement. Une Visionneuse de l'espace de travail peut se connecter au point de terminaison SQL et lire les données du lakehouse en T-SQL — lecture seule ne veut pas dire aveugle, comme la partie 2 l'a averti. Si les données elles-mêmes doivent être restreintes, c'est la gouvernance, dans la partie 10, pas un rôle d'espace de travail.

## Comment les données entrent

Il n'y a pas une seule bonne façon de charger un lakehouse ; le choix dépend de la source, du volume et de la personne qui fait le travail. Les options documentées par Fabric sont : les notebooks (code Spark), les pipelines (l'activité de copie et d'autres outils d'intégration), les Dataflows Gen2 (préparation low-code et visuelle), et les raccourcis dans OneLake — des références en direct et en lecture seule vers des données qui vivent ailleurs, y compris chez d'autres locataires, sans les copier ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)).

Pour une petite équipe de programme, l'ordre de démarrage honnête est : d'abord téléverser un fichier à la main, puis automatiser le chemin qui fait mal. Chargez un petit CSV que vous connaissez déjà dans Fichiers, convertissez-le en table Delta dans Tables, et interrogez-le via le point de terminaison SQL. Une fois cette boucle en place — modifiez une valeur dans la source, rechargez, regardez la requête suivre — placez ensuite un pipeline ou un dataflow devant, sur une planification, pour que la boucle tourne sans vous.

## Organiser les tables : bronze, argent, or

Un lakehouse avec une table est une démonstration. Un lakehouse avec quarante tables est un projet, et il lui faut un schéma d'organisation avant l'arrivée de la quarantième table. Le schéma utilisé par le tutoriel de bout en bout de Fabric lui-même est l'architecture médaillon : **bronze** pour les données brutes telles qu'elles sont arrivées, **argent** pour les données validées et dédupliquées, et **or** pour les données très raffinées, prêtes pour le métier ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-introduction)).

En termes de programme : bronze est l'export d'enquête exactement tel qu'il est arrivé, avec ses défauts — jamais modifié sur place, pour qu'on puisse toujours tout redériver à partir de lui. Argent est la même donnée nettoyée : doublons supprimés, codes standardisés, dates analysées, une ligne par répondant. Or est les tables que le rapport lit réellement : une ligne par indicateur par région par période, avec la définition de l'indicateur appliquée. Chaque couche est une table Delta dans le même lakehouse, et chaque couche est dérivée de la précédente — de sorte que, quand un chiffre est contesté, on peut le remonter, couche par couche, jusqu'au fichier brut.

Il ne faut pas trois lakehouses pour cela. Un lakehouse, avec les couches sous forme de tables (ou de dossiers et de schémas à l'intérieur), est la version pour petite équipe. Ce qui compte, c'est la discipline : bronze n'est jamais modifié, argent n'est jamais utilisé directement pour le rapportage, et or est la seule couche que le modèle sémantique lit.

## Lakehouse ou entrepôt ?

La partie 4 traitera cette question proprement, mais la version courte appartient ici, car elle décide si un lakehouse est même le bon élément. Les deux partagent le même moteur SQL et stockent les données au format Delta sur OneLake. Les différences tiennent aux outils préférés, aux types de données et aux types de charge de travail ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)) :

|  | Lakehouse | Entrepôt |
| --- | --- | --- |
| **Outil de développement principal** | Apache Spark (Python, Scala, SQL, R) | T-SQL |
| **Types de données** | Structurées et non structurées | Structurées |
| **Transactions multi-tables** | Non | Oui |
| **Idéal pour** | Ingénierie des données, science des données, architectures médaillon | Rapportage BI, modélisation dimensionnelle, équipes SQL d'abord |

On peut utiliser les deux dans le même espace de travail — par exemple, charger et transformer les données dans un lakehouse avec Spark, puis exposer les jeux de données nettoyés à un entrepôt pour le rapportage SQL. Pour une équipe de programme qui débute, le lakehouse est généralement le premier bon élément : les données arrivent désordonnées, en fichiers, et Spark plus le point de terminaison SQL couvrent à la fois le nettoyage et l'interrogation.

## Essayez vous-même : un lakehouse en un après-midi

Dans l'espace de travail d'essai de la partie 2, avec un petit extrait de programme que vous connaissez déjà — une table d'indicateurs, une liste d'activités :

1. **Créez un lakehouse.** Dans l'espace de travail, Nouvel élément, puis Lakehouse. Donnez-lui un nom de projet simple, comme `programme-indicators`.
2. **Téléversez le fichier brut dans Fichiers.** Prenez le petit CSV et téléversez-le dans la zone Fichiers. C'est votre bronze : ne le modifiez pas.
3. **Chargez-le dans une table.** Dans l'explorateur du lakehouse, utilisez Charger vers les tables pour transformer le CSV en table Delta dans Tables. Ouvrez le point de terminaison SQL et exécutez un `SELECT` rapide avec un comptage et quelques regroupements. Si les comptages correspondent au fichier, la plomberie fonctionne.
4. **Nettoyez-le dans une deuxième table.** Dans un notebook, ou avec un dataflow, lisez la table bronze, supprimez les doublons, standardisez les codes, et écrivez le résultat comme table argent. Interrogez les deux tables via le point de terminaison et comparez les nombres de lignes — la différence est le nettoyage, rendu visible.
5. **Construisez la table or et le modèle.** Agrégez la table argent en une ligne par indicateur par région par période, puis créez un modèle sémantique sur la table or uniquement, en écrivant la définition de chaque mesure au fur et à mesure.
6. **Construisez une page de rapport à partir du modèle.** Un graphique qui répond à une question, comme la progression par rapport à la cible par région. Puis modifiez une valeur dans le fichier source, rechargez les couches, et regardez le rapport suivre.

## Cinq conseils avant de charger quoi que ce soit de sérieux

1. **Bronze est en lecture seule, toujours.** Le fichier brut tel qu'il est arrivé est votre preuve. Si vous le modifiez, vous ne pourrez plus jamais prouver ce que l'original disait — et dans le rapportage de programme, cette preuve est le produit.
2. **Si SQL ne peut pas le voir, vérifiez où il vit.** Un fichier dans Fichiers est invisible pour le point de terminaison, et un fichier non Delta dans Tables l'est aussi. Convertissez-le en Delta, dans Tables, et il apparaît.
3. **Nommez les tables par couche et par sujet, pas par date.** `silver_survey_responses`, et non `survey_final_v2`. Un nom de table est de la documentation, et la personne suivante lit la liste des tables avant toute autre chose.
4. **Gardez à l'esprit le problème des petits fichiers.** Les tables Delta accumulent de petits fichiers au fur et à mesure des ajouts ; la maintenance du lakehouse dans Fabric peut les réécrire (OPTIMIZE) et supprimer les fichiers dont on n'a plus besoin (VACUUM), et un pipeline peut exécuter cette maintenance selon une planification. Vous n'en avez pas besoin le premier jour — mais sachez que cela existe avant le dixième chargement, pas après le centième.
5. **Ne produisez pas de rapports à partir d'argent.** Le rapport lit or, or est dérivé d'argent, argent de bronze. Le jour où quelqu'un construit un tableau de bord directement sur une table à moitié nettoyée est le jour où deux rapports se contredisent sans que personne puisse dire pourquoi.

Un lakehouse n'est pas une base de données vers laquelle on migre ; c'est un endroit où les fichiers deviennent des tables, et les tables deviennent des réponses, sur la même copie des données. Si les deux zones sont bonnes et les couches honnêtes, le reste de la série — pipelines, dataflows, notebooks, modèles sémantiques — a une base solide sur laquelle s'appuyer.

Dans la partie 4, la question que cet article a différée : **lakehouse ou entrepôt ?** — comment choisir, et quand utiliser les deux.
