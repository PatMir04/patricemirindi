---
title: "Qu'est-ce que Microsoft Fabric ? La carte avant les outils"
slug: "what-is-microsoft-fabric"
lang: "fr"
date: "2026-12-15"
summary: "En fin de mois, le rapportage ressemble souvent aux mêmes chiffres recopiés entre tableurs, un fichier Power BI et un pipeline dont plus personne n'est vraiment responsable. Microsoft Fabric remplace ce bricolage par une seule plateforme : sept charges de travail qui partagent un même lac, OneLake, et un même pool de capacité — les données sont copiées une fois, gouvernées une fois, et le rapport part de la même source."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "OneLake", "Power BI", "Data Pipelines"]
sources: [{"title": "What is Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview"}]
published: true
review_ok: []
---

Imaginez un cycle de rapportage de fin de mois dans une petite équipe de programme. Les données des indicateurs vivent dans un export d'enquête, les chiffres financiers dans un tableur, et le tableau de bord dans un fichier Power BI construit il y a deux ans. Entre les deux, un pipeline dont plus personne n'est vraiment responsable. Chaque mois, quelqu'un — en général toujours la même personne — recopie, réconcilie et revérifie les mêmes chiffres, et la réunion qui suit sert à débattre de la version correcte plutôt qu'à décider quoi que ce soit.

Microsoft Fabric existe pour exactement cette situation. C'est la plateforme que j'utilise désormais pour remplacer le bricolage par une seule chaîne, et cette série la parcourt concept par concept, dans l'ordre où l'on rencontre chaque pièce.

## Une seule plateforme, une seule copie des données

Microsoft Fabric est une plateforme d'analyse livrée en logiciel-service : ingestion, transformation, traitement en temps réel, analyse et rapportage dans un seul environnement, sans infrastructure distincte à provisionner par outil ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview)). L'idée tient en une phrase : au lieu d'acheter un lac, un entrepôt, un outil d'intégration et un outil de BI, puis de les relier soi-même, on dispose d'une seule plateforme où tous lisent au même endroit.

Cet endroit s'appelle **OneLake**. C'est un lac de données unique et logique pour toute l'organisation — Microsoft le compare à OneDrive pour les fichiers — construit sur Azure Data Lake Storage, et chaque charge de travail de Fabric y stocke ses données et y accède. La conséquence pratique est celle qui compte : un jeu de données est stocké une fois, au format ouvert Delta Lake, et les outils d'ingénierie, d'entreposage, de science des données et de rapportage travaillent tous sur cette même copie, au lieu de garder chacun la leur. Fini l'export d'une table d'un système pour qu'un autre système l'importe, et fini de se demander quelle copie est à jour.

L'autre moitié de l'unification, c'est le calcul. Les charges de travail partagent un même pool de capacité plutôt que d'avoir chacune sa facture et son dimensionnement. Il faut toujours surveiller ce que cette capacité consomme — les conseils ci-dessous y reviennent — mais on cesse de payer la taxe de cinq systèmes à moitié vides.

## La carte : les charges de travail, en langage clair

Fabric organise ses outils par rôle. Il y a sept charges de travail, et il n'est pas nécessaire de toutes les utiliser dès le premier jour :

- **Power BI** — là où les données deviennent des rapports et des tableaux de bord pour ceux qui décident. Son atout propre à Fabric est le Direct Lake : un rapport peut lire directement les tables Delta dans OneLake, sans étape d'importation ni actualisation séparée.
- **Data Factory** — la charge de travail d'intégration : elle fait entrer les données depuis plus de 200 connecteurs natifs, avec des pipelines pour orchestrer les étapes et des Dataflows Gen2 pour les transformations Power Query.
- **Data Engineering** — des notebooks et des tâches Apache Spark pour les transformations massives en code, qui écrivent des tables Delta immédiatement utilisables par les autres charges de travail.
- **Data Warehouse** — un entrepôt SQL entièrement géré, qui sépare le calcul du stockage et conserve ses données nativement au format Delta Lake, pour les équipes qui pensent en T-SQL.
- **Data Science** — construire, déployer et exploiter des modèles d'apprentissage automatique directement sur les données de OneLake, avec suivi des expériences et registre des modèles.
- **Real-Time Intelligence** — les données en mouvement : lectures de capteurs, journaux, clics et flux d'événements, analysés au fur et à mesure de leur arrivée.
- **Databases** — des bases de données transactionnelles dans Fabric, avec la mise en miroir (mirroring) qui réplique en continu les données de systèmes comme Azure SQL Database, Cosmos DB, Databricks et Snowflake vers OneLake.

Deux fonctionnalités méritent d'être mentionnées dès ce premier article, parce qu'elles changent la façon de planifier. Les **raccourcis (shortcuts)** permettent à OneLake de pointer vers des données qui vivent ailleurs — un compte de stockage Azure, Amazon S3, Google Cloud Storage — et de les interroger sur place, sans les copier. Et la **mise en miroir** maintient un système source répliqué dans OneLake en quasi-temps réel, là encore sans construire de pipeline à la main. Les deux existent pour que « faire entrer les données dans Fabric » ne signifie pas toujours « copier les données dans Fabric ».

## Comment les pièces s'assemblent

Pour la chaîne de rapportage dont parle cette série, le flux est le même que celui que j'ai décrit en reliant mes propres compétences : les sources, puis un pipeline automatisé, puis un modèle, puis un tableau de bord.

Une version concrète : les données d'enquêtes et de programmes, ainsi que des données opérationnelles comme celles de Dynamics 365 Finance & Operations reliées à Fabric, atterrissent dans un **lakehouse** — un ensemble de fichiers, de dossiers et de tables Delta qui agit comme une base de données au-dessus du lac. Un pipeline Data Factory, ou un flux Dataflows Gen2, les ingère et les transforme selon un calendrier. Les tables nettoyées alimentent un **modèle sémantique** — l'endroit unique où chaque indicateur est défini une fois, pour que deux équipes, avec les mêmes données, produisent le même chiffre. Et les rapports Power BI lisent ce modèle, en mode Direct Lake quand c'est pertinent, de sorte que les chiffres de fin de mois se mettent à jour sans que personne ne réexporte un fichier.

C'est toute la série en un paragraphe. Chaque article suivant prend une pièce de cet ensemble — espaces de travail, lakehouses, pipelines, Dataflows Gen2, notebooks, modèles sémantiques, déploiement, gouvernance — et la rend utilisable à elle seule.

## Essayez vous-même : un premier lakehouse en un après-midi

Il n'est pas nécessaire d'avoir un compte Azure pour essayer Fabric, et un espace de travail d'essai suffit pour en comprendre la forme. Voici le plus petit exercice utile :

1. **Démarrez un essai et créez un espace de travail.** L'espace de travail est le conteneur où tout vit — la partie 2 le couvre en détail, alors pour l'instant créez-en un et donnez-lui un nom simple, par exemple `fabric-learning`.
2. **Créez un lakehouse à l'intérieur.** C'est l'élément qui contient vos fichiers et vos tables Delta, et il est livré avec un point de terminaison SQL que vous pouvez interroger.
3. **Chargez un vrai fichier.** Prenez un petit extrait de programme que vous connaissez déjà — une table d'indicateurs, une liste d'activités — et téléversez le CSV dans la zone Files du lakehouse. Petit et familier vaut mieux que gros et impressionnant : vous voulez reconnaître les chiffres faux quand vous les voyez.
4. **Transformez-le en table.** Chargez le fichier dans une table Delta, puis ouvrez le point de terminaison SQL et lancez un rapide `SELECT` avec un comptage et quelques regroupements. Si les comptes correspondent au fichier, la plomberie fonctionne.
5. **Construisez un modèle sémantique sur la table.** Limitez-vous à un seul sujet et à une poignée de mesures, et notez la définition de chaque mesure au fur et à mesure — cette définition est le produit, pas le visuel.
6. **Construisez une page de rapport à partir du modèle.** Un seul graphique qui répond à une seule question, par exemple l'avancement par rapport à la cible par région. Puis modifiez une valeur dans le fichier source, actualisez le pipeline et regardez le rapport suivre. Cette boucle — modifier, actualiser, rapporter — est la sensation que Fabric vend.

## Cinq conseils avant de construire quoi que ce soit de sérieux

1. **Définissez l'indicateur avant de construire le pipeline.** L'erreur la plus coûteuse dans Fabric, c'est d'automatiser un chiffre sur lequel personne ne s'est mis d'accord. Écrivez la définition — numérateur, dénominateur, qui compte — avant de configurer un seul connecteur.
2. **Un modèle sémantique par sujet, pas un par rapport.** Dix rapports sur dix modèles légèrement différents, c'est l'ancien bricolage avec un nouveau logo. Le modèle est l'endroit où vit la confiance.
3. **Commencez petit sur la capacité et surveillez-la.** Un essai sert à apprendre la forme, pas à porter des charges de production. Vérifiez ce que chaque exécution consomme avant de la planifier quotidiennement.
4. **Gardez l'espace de travail ordonné dès le début.** Un espace de travail par projet ou par équipe, des noms simples, aucun élément de test dans l'espace de travail de production. La partie 2 entre dans le détail.
5. **Mettez la gouvernance en place dès le premier jour, légèrement.** Les rôles sur l'espace de travail, les étiquettes de confidentialité là où les données le justifient, et l'habitude de vérifier qui peut voir quoi — cela coûte bien moins cher que de l'ajouter après la première erreur de partage.

Rien de tout cela n'exige une grande équipe ni un gros budget. Une petite équipe de programme peut faire tourner toute la chaîne — la même chaîne que cette série construira pièce par pièce — et l'intérêt d'apprendre Fabric n'est pas l'outil lui-même. C'est que la réunion de fin de mois cesse de porter sur la question de savoir quelle copie des chiffres est la bonne, et commence à porter sur ce que les chiffres signifient.

Dans la partie 2, la pièce suivante de la carte : **les espaces de travail** — où tout vit, qui peut y faire quoi, et comment organiser un projet pour qu'il survive à la première passation.
