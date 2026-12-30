---
title: "Les pipelines dans Microsoft Fabric : copier et orchestrer les mouvements de données"
slug: "fabric-pipelines"
lang: "fr"
date: "2026-12-30"
summary: "Un pipeline Fabric est un regroupement logique d'activités qui accomplissent ensemble une tâche de données — copier, nettoyer, charger, notifier — géré, déployé et planifié comme une seule unité. Cet article présente les trois types d'activités, le raccourci du travail de copie, les planifications et les déclencheurs, et la discipline qui rend un chargement planifié sûr à relancer : l'idempotence."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Data Factory", "Pipelines", "Mouvement de données", "Orchestration"]
sources: [{"title": "Pipeline overview - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview"}, {"title": "Ingest data into your warehouse using pipelines - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-pipelines"}]
published: true
review_ok: []
---

La partie 4 a choisi les magasins de données : un lakehouse, un warehouse, ou les deux, avec les données conservées une seule fois dans OneLake. Mais un magasin ne se remplit pas tout seul. Il faut y faire entrer les données — l'export d'enquête de l'équipe de terrain, l'extrait mensuel du programme, le nouveau fichier d'un partenaire — puis recommencer le mois suivant, et celui d'après. Fait à la main, ce travail échoue dès que quelqu'un est en congé, ou débordé, ou oublie simplement quel fichier a déjà été chargé. Un pipeline est la réponse de Fabric à ce mode d'échec : le mouvement devient un travail défini et répétable, qui s'exécute selon un calendrier au lieu de dépendre de la mémoire de quelqu'un.

## Ce qu'est un pipeline

Un pipeline dans Microsoft Fabric Data Factory est un regroupement logique d'activités qui accomplissent ensemble une tâche — par exemple, un ensemble d'activités qui ingèrent et nettoient des données de journal, puis déclenchent un flux de données pour les analyser ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). Le mot clé est *regroupement* : on gère, on déploie et on planifie le pipeline comme un ensemble, au lieu de gérer chaque activité séparément. On ne planifie pas une copie, puis on se souvient de planifier le nettoyage, puis on se souvient de planifier le chargement. On planifie le pipeline, et le pipeline exécute ses activités dans l'ordre défini.

L'exemple de Microsoft Learn est celui d'un détaillant qui doit traiter chaque jour les données de ventes de plusieurs magasins : collecter les données des caisses, des commandes en ligne et des bases d'inventaire ; les valider et les nettoyer ; les transformer en calculant les totaux quotidiens et en appliquant les règles métier ; les charger dans le warehouse ; et prévenir l'équipe de veille économique quand les données sont prêtes. Un pipeline automatise tout ce flux — il s'exécute selon un calendrier, gère les erreurs et montre chaque étape. Remplacez « ventes quotidiennes » par « données mensuelles du programme » et la forme est exactement celle dont une équipe de programme a besoin : collecter l'export d'enquête et l'extrait du partenaire, les valider et les nettoyer, calculer les indicateurs, charger les tables gold, et dire à l'équipe de reporting que les chiffres sont prêts.

## Trois types d'activités

Les activités sont les briques d'un pipeline, et il en existe trois types principaux ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)) :

- **Les activités de mouvement de données** copient les données entre des sources et des destinations. La principale est l'activité Copier les données : prendre un fichier, une table ou un extrait d'un endroit et le déposer dans un autre — un CSV dans le lakehouse, une table dans le warehouse.
- **Les activités de transformation de données** nettoient, agrègent et remodèlent les données. Dans Fabric, elles comprennent Dataflow Gen2, les notebooks, les définitions de tâches Spark, les procédures stockées et les scripts SQL. Un pipeline ne fait généralement pas lui-même la transformation lourde ; il appelle l'outil qui le fait, dans le bon ordre.
- **Les activités de flux de contrôle** ajoutent la logique : conditions, boucles, variables et gestion des erreurs. Ce sont elles qui transforment une liste d'étapes en un flux de travail — *si la validation échoue, arrêter et alerter quelqu'un au lieu de charger des données erronées ; s'il s'agit du premier chargement du mois, exécuter la copie complète, sinon la copie incrémentielle.*

On enchaîne les activités, et quand une activité se termine, elle peut déclencher la suivante selon le succès, l'échec ou l'achèvement. Cet enchaînement est là où se trouve l'essentiel de la valeur. Un pipeline qui copie des données puis les charge, que la copie ait réussi ou non, vaut à peine mieux que de le faire à la main. Un pipeline qui ne charge qu'en cas de succès, et qui envoie une alerte en cas d'échec, est un processus auquel on peut faire confiance pendant qu'on fait autre chose.

## Le travail de copie : le raccourci pour un déplacement simple

Pour un déplacement simple d'une source vers une destination, Fabric propose un raccourci guidé : le travail de copie. On le crée depuis l'écran d'accueil de l'espace de travail — **+ Nouvel élément**, puis **Travail de copie** sous Obtenir des données — on choisit la source dans le catalogue OneLake, on prévisualise le jeu de données, on choisit la destination, puis le mode de copie : **Copie complète**, qui charge toutes les données sources à chaque exécution, ou **Incrémentielle**, qui ne charge que les lignes modifiées depuis l'exécution précédente ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-pipelines)). On vérifie le résumé, on sélectionne **Enregistrer + Exécuter**, et le canevas du pipeline affiche une activité de travail de copie avec sa source et sa destination déjà configurées.

Le travail de copie est la bonne première étape pour une équipe qui n'a jamais construit de pipeline : un déplacement, qui fonctionne, en quelques minutes, sans code. Mais c'est un point de départ, pas toute l'histoire. Dès que le déplacement a besoin d'une étape de nettoyage avant, d'un contrôle après, ou d'un comportement différent en cas d'échec, on quitte l'assistant du travail de copie pour le canevas complet du pipeline et on ajoute des activités autour de la copie. Apprenez d'abord le travail de copie, puis dépassez-le délibérément.

## Comment fonctionne une exécution : planification, déclencheur, paramètres

Une exécution de pipeline a lieu quand un pipeline s'exécute, et chaque exécution reçoit son propre identifiant unique, utilisable pour le suivi et la surveillance ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). Il y a trois façons de la démarrer :

- **À la demande :** sélectionnez **Exécuter** dans l'éditeur de pipeline pour déclencher une exécution immédiate. Enregistrez d'abord les modifications — l'exécution utilise la version enregistrée.
- **Planifiée :** configurez des exécutions automatiques selon l'heure et la fréquence, en précisant les dates de début et de fin, la fréquence et le fuseau horaire. C'est le cas du chargement mensuel : l'export d'enquête arrive le 5, le pipeline s'exécute le 6 à 7 h, chaque mois, sans que personne ait à s'en souvenir.
- **Déclenchée par un événement :** utilisez des déclencheurs d'événements pour démarrer le pipeline quand quelque chose se produit, comme l'arrivée de nouveaux fichiers dans un lac de données ou des modifications dans une base de données. Le pipeline attend les données au lieu de s'exécuter sur une horloge et de ne rien trouver.

Deux autres composants rendent les pipelines réutilisables au lieu d'être à usage unique. **Les paramètres** permettent de transmettre des valeurs différentes à chaque exécution, pour que le même pipeline traite des jeux de données différents ou utilise des configurations différentes — un seul pipeline, exécuté une fois par pays avec le pays comme paramètre, au lieu de trois pipelines presque identiques. **Les variables** stockent des valeurs temporaires pendant l'exécution, que l'on utilise pour transmettre des données entre activités ou prendre des décisions selon les conditions d'exécution — le nombre de lignes de l'étape de copie, par exemple, qui décide si l'étape de chargement s'exécute ou non.

## La surveillance : savoir ce qui s'est passé

Fabric fournit une surveillance des pipelines : la progression en temps réel pendant l'exécution, avec un indicateur visuel pour le statut de chaque activité ; l'historique des exécutions pour examiner les exécutions passées et repérer les tendances ; des métriques de performance sur les temps d'exécution et l'utilisation des ressources ; et une piste d'audit qui enregistre qui a exécuté quel pipeline et quand, avec les heures de début et de fin, la durée des activités, les messages d'erreur et la traçabilité des données ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). Pour une équipe de programme, l'historique des exécutions est le héros discret : quand un bailleur demande pourquoi les chiffres de mars ont changé, la réponse n'est pas un souvenir mais un relevé — quel pipeline a tourné, quand, combien de temps a pris chaque étape, et si quelque chose a échoué puis été relancé.

Ce relevé rend aussi un pipeline vérifiable d'une façon qu'un chargement manuel ne sera jamais. Une personne qui copie des fichiers à la main ne laisse aucune trace. Un pipeline en laisse une, par construction.

## La discipline qui rend les relances sûres : l'idempotence

Planifier un pipeline crée un nouveau risque qu'un processus manuel n'a pas : le pipeline va s'exécuter à nouveau. Il s'exécutera selon le calendrier, il sera relancé après un échec, et quelqu'un le relancera à la main pour « être sûr ». Si exécuter deux fois le même chargement crée des doublons ou des doubles comptages, chacune de ces relances corrompt les données. Un pipeline n'est sûr à planifier que s'il est **idempotent** — produisant le même résultat, quel que soit le nombre de fois où le même chargement s'exécute.

Quatre motifs font l'essentiel du travail, et ce sont les mêmes que Patrice utilise dans les pipelines qu'il conçoit pour ses clients :

1. **Charger par partition, pas par ajout.** Rattachez chaque exécution à une date métier ou à un lot, et écrasez cette partition — `INSERT OVERWRITE`, ou `replaceWhere` de Delta Lake sur la colonne de partition — au lieu d'y ajouter des lignes. Relancer réécrit simplement la même tranche.
2. **Faire un upsert sur la clé métier.** Quand les lignes arrivent une à une, utilisez `MERGE` : correspondance sur la clé naturelle, mise à jour si la ligne a changé, insertion si elle est nouvelle. La même ligne source peut arriver plusieurs fois et n'exister qu'une fois.
3. **Dédupliquer explicitement avant d'écrire.** `ROW_NUMBER()` sur la clé métier, ordonné par l'horodatage de mise à jour le plus récent, en gardant la ligne 1 — parce que les sources renvoient effectivement des enregistrements, et que le pipeline doit le supposer.
4. **Publier de façon atomique.** Déposez et nettoyez dans une zone de transit, vérifiez les nombres de lignes et les clés, puis seulement ensuite basculez ou fusionnez vers la table que lisent les utilisateurs. Une exécution échouée laisse donc la dernière bonne version intacte, jamais une table à moitié chargée.

Deux habitudes en appui complètent le tableau : conservez un point de contrôle ou un filigrane de ce qui a déjà été traité, pour que les chargements incrémentaux reprennent au lieu de recommencer depuis le début ; et faites arriver les données tardives dans leur propre partition de date métier plutôt que dans celle du jour, pour que l'historique reste juste quand une équipe de terrain envoie les données de mars en avril. Un pipeline construit ainsi peut être relancé, rattrapé et réexécuté par n'importe qui dans l'équipe sans un appel téléphonique d'abord — ce qui est tout l'intérêt de l'automatiser.

## Essayez vous-même : automatisez un chargement en un après-midi

Dans l'espace de travail d'essai de la partie 2, avec le petit extrait de programme de la partie 3 :

1. **Commencez par un travail de copie.** Déplacez l'extrait vers le lakehouse avec l'assistant guidé — copie complète d'abord. Exécutez-le à la demande et observez l'exécution dans la vue de surveillance, avec son propre identifiant.
2. **Ajoutez une deuxième activité, enchaînée sur le succès.** Après la copie, ajoutez un notebook ou une procédure stockée qui valide le chargement — un nombre de lignes, une vérification que chaque code de région est connu. Enchaînez-la pour qu'elle ne s'exécute que si la copie a réussi, et ajoutez une branche de flux de contrôle qui arrête le pipeline et signale une erreur si le contrôle échoue.
3. **Rendez-le idempotent avant de le planifier.** Modifiez le chargement pour écraser la partition de date métier au lieu d'ajouter des lignes. Puis exécutez le pipeline deux fois de suite, exprès, et confirmez que la table est identique après la deuxième exécution. Ce test — l'exécuter deux fois, rien ne change — est le test qui donne le droit de le planifier.
4. **Planifiez-le, avec un paramètre.** Donnez au pipeline un paramètre pour la date métier, planifiez-le pour une exécution quotidienne ou hebdomadaire, et transmettez une date différente lors de la prochaine exécution manuelle pour prouver que le même pipeline gère une autre tranche.
5. **Lisez l'historique des exécutions.** Après deux ou trois exécutions, ouvrez la vue de surveillance et répondez à trois questions à partir du seul relevé : quand chaque exécution a-t-elle commencé et terminé, combien de temps a pris chaque activité, et quelque chose a-t-il échoué ? Si vous pouvez répondre à partir de l'historique, le pipeline est documenté. Sinon, ajoutez la journalisation avant que le pipeline devienne important.

## Cinq conseils avant d'automatiser

1. **Commencez simplement, puis ajoutez de la complexité.** Une copie, qui fonctionne et qui est surveillée, vaut mieux qu'un flux de cinq activités que personne n'a vu s'exécuter de bout en bout. Ajoutez la validation, puis les branchements, puis les paramètres — un à la fois, chacun vérifié.
2. **Paramétrez les connexions et les chemins de fichiers.** Un pipeline dont le nom du fichier source est écrit en dur doit être modifié pour chaque nouveau fichier. Les paramètres sont ce qui fait qu'un seul pipeline sert de nombreux chargements.
3. **Prévoyez l'échec, pas seulement le succès.** La logique de nouvelle tentative et un chemin alternatif en cas d'échec font partie de la conception, pas une réflexion après coup. Décidez à l'avance ce qui se passe quand le fichier source est absent : le pipeline attend-il, échoue-t-il bruyamment, ou charge-t-il les données d'hier en le disant ?
4. **Testez avec des données d'exemple avant la production.** Validez le pipeline sur un petit extrait connu — dont vous connaissez déjà le bon nombre de lignes et les bonnes valeurs d'indicateurs — avant de le pointer vers le vrai chargement mensuel.
5. **Examinez régulièrement les temps d'exécution.** Une copie qui prenait deux minutes en janvier et vingt en juin vous dit quelque chose sur la source, le volume ou la conception. La vue de surveillance ne sert pas seulement aux échecs ; c'est là que la lente dégradation apparaît d'abord.

Un pipeline ne rend pas les données meilleures. Il rend le mouvement des données fiable, visible et répétable — et il rend la question « le chargement a-t-il tourné ? » à laquelle on peut répondre à partir d'un relevé plutôt que de mémoire. C'est ce qui transforme une course mensuelle en un processus qu'une petite équipe peut réellement maintenir.

Dans la partie 6, le travail descend d'un cran : **Dataflows Gen2** — les transformations Power Query dans un canevas low-code, et quand choisir un flux de données plutôt qu'une activité de pipeline pour le nettoyage lui-même.
