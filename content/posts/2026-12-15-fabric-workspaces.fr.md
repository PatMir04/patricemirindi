---
title: "Les espaces de travail dans Microsoft Fabric : là où tout vit"
slug: "fabric-workspaces"
lang: "fr"
date: "2026-12-15"
summary: "Un espace de travail Fabric est le conteneur où vit chaque élément — et la première frontière de sécurité de toute la plateforme. Un espace de travail par projet, quatre rôles, une capacité : si cette forme est bonne, le lakehouse, le pipeline et le rapport en héritent. Si elle est mauvaise, on passe le projet à démêler qui peut voir quoi."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Workspaces", "OneLake", "Power BI"]
sources: [{"title": "Roles in workspaces in Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces"}, {"title": "Create a workspace", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-get-started"}]
published: true
review_ok: []
---

La partie 1 a dessiné la carte de Microsoft Fabric : sept charges de travail, un seul lac, un seul pool de capacité. Cet article porte sur la première chose que l'on touche réellement sur cette carte : l'espace de travail. C'est le conteneur où tout vit, et c'est aussi la première frontière de sécurité de la plateforme. Chaque lakehouse, pipeline, notebook, modèle sémantique et rapport se trouve dans un espace de travail, et les décisions prises à ce sujet déterminent qui peut voir quoi, ce que le travail coûte à exécuter, et si un projet survit à sa première passation.

## Ce qu'est un espace de travail

Un espace de travail est un conteneur d'éléments Fabric qui repose sur OneLake et divise le lac en conteneurs distincts, sécurisables indépendamment ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces)). Pour reprendre l'image de la partie 1 — OneLake comme OneDrive pour les fichiers : si OneLake est tout le lecteur, un espace de travail est un dossier partagé avec son propre verrou. Deux espaces de travail peuvent contenir le même type d'éléments sans jamais se voir.

C'est tout l'intérêt. Un espace de travail n'est pas un dossier de rangement ; c'est l'unité de collaboration, de sécurité et de facturation. Les personnes qu'on y ajoute, la capacité sur laquelle il tourne et les éléments qu'il contient vont ensemble. La première question de conception n'est donc jamais « que mettre dans un espace de travail ? », mais « pour qui est ce projet, et que doit-on autoriser ? »

La réponse, pour une petite équipe de programme, est presque toujours un espace de travail par projet. Un espace de travail par programme, ou par projet dans un programme, regroupe les définitions d'indicateurs, le pipeline et le rapport d'un même travail, avec un même ensemble de personnes. L'alternative — un immense espace de travail pour tout, ou un espace de travail par personne — est la façon dont les équipes se retrouvent avec un lakehouse que personne ne trouve et un rapport que personne n'ose toucher.

Une exception à connaître : chaque utilisateur dispose aussi d'un espace de travail personnel, « Mon espace de travail », qui lui appartient seul. C'est là que vont les expériences en solo. Dès qu'une deuxième personne a besoin du travail, il appartient à un espace de travail partagé.

## Qui peut faire quoi : quatre rôles

L'accès à un espace de travail est contrôlé par quatre rôles, et un rôle s'applique à tous les éléments de l'espace de travail. Il n'y a pas d'exception par élément à ce niveau : si quelqu'un est Visionneuse, il peut tout voir dans l'espace de travail ; s'il est Contributeur, il peut tout modifier. C'est pourquoi la décision sur les rôles compte plus que n'importe quel paramètre à l'intérieur d'un élément.

- **Administrateur (Admin)** — le contrôle total. Seul un Administrateur peut mettre à jour ou supprimer l'espace de travail, ajouter ou retirer des personnes (y compris d'autres Administrateurs), connecter l'espace de travail à un dépôt Git, ou créer une identité d'espace de travail. À réserver à une ou deux personnes qui possèdent l'espace de travail.
- **Membre (Member)** — construit le contenu et gère l'équipe. Un Membre peut créer, modifier et supprimer des éléments, exécuter des pipelines et des notebooks, partager du contenu, et ajouter des personnes comme Membre, Contributeur ou Visionneuse. Un Membre ne peut pas ajouter d'Administrateurs et ne peut retirer personne — modifier ou retirer un accès est le travail d'un Administrateur.
- **Contributeur (Contributor)** — fait le travail concret. Un Contributeur peut créer, modifier et supprimer des éléments, exécuter des pipelines et des notebooks, mais ne peut pas gérer les accès. C'est le bon rôle pour l'ingénieur données ou le développeur de rapports qui construit.
- **Visionneuse (Viewer)** — lit, ne modifie pas. Une Visionneuse peut ouvrir le contenu, voir les sorties des pipelines et des notebooks, et lire les données. Un détail surprend beaucoup d'équipes : une Visionneuse peut tout de même se connecter au point de terminaison SQL d'un lakehouse ou d'un entrepôt et lire les données en T-SQL. Visionneuse signifie lecture seule, pas aveugle.

Attribuez les rôles à des personnes ou à des groupes — un groupe de sécurité ou un groupe Microsoft 365 — plutôt qu'à des individus un par un. Un groupe survit au départ d'un collègue ; une liste de noms, non. Et appliquez la même règle qu'avec les définitions d'indicateurs de la partie 1 : décidez qui compte avant de construire. Ajoutez les personnes à la création de l'espace de travail, pas après la première erreur de partage.

## La capacité : ce sur quoi tourne l'espace de travail

Un espace de travail ne tourne pas tout seul. Il est affecté à une capacité — le pool partagé de calcul dont les charges de travail se servent — et cette affectation fait partie de sa création. Quand on crée un espace de travail, sous Avancé, on choisit son type : une capacité d'essai Fabric, une capacité Fabric payante, ou une capacité Power BI Premium ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-get-started)). Commencez par l'essai gratuit pendant l'apprentissage : inscrivez-vous d'abord à l'essai gratuit de Fabric, puis créez l'espace de travail sur la capacité d'essai.

Deux conséquences découlent de ce choix. D'abord, la capacité est partagée entre les espaces de travail qui y sont affectés, donc un pipeline lourd dans un espace de travail peut ralentir un rapport dans un autre — c'est la raison pour laquelle la partie 1 disait de surveiller ce que chaque exécution consomme. Ensuite, un espace de travail peut être déplacé vers une autre capacité plus tard : l'essai n'est donc pas un piège. On apprend sur l'essai, puis on déplace l'espace de travail vers une capacité payante quand le travail devient de la production. L'espace de travail, ses éléments et ses personnes se déplacent ensemble.

## Organiser un projet pour qu'il survive à la première passation

Les espaces de travail sont aussi l'endroit où un projet devient maintenable. Trois habitudes, toutes bon marché au début et coûteuses plus tard :

1. **Un espace de travail par projet, des noms simples.** `seymour-index-reporting`, et non `test-final-v2`. Les noms sont la première documentation qu'un nouveau collègue lit, et la liste des espaces de travail est la première page qu'il ouvre.
2. **Séparer le développement de la production.** La version aboutie, ce sont les pipelines de déploiement : un espace de travail affecté à une étape de développement, un autre au test, un autre à la production, avec promotion du contenu entre eux. Ce n'est pas nécessaire dès le premier jour — mais ne construisez pas votre seule copie d'un rapport dans le même espace de travail où vous expérimentez. Un espace de travail pour apprendre et un espace de travail pour le vrai travail, c'est la version minimale de la même idée.
3. **Connecter l'espace de travail à Git tôt.** Seul un Administrateur peut le faire, et cela demande une capacité Fabric, mais une fois connecté, les éléments de l'espace de travail sont versionnés comme n'importe quel code. C'est ce qui rend la passation possible : la personne suivante peut voir ce qui a changé, quand, et pourquoi, au lieu d'hériter d'un espace de travail dont l'historique vit dans la mémoire de quelqu'un.

Fabric permet aussi aux administrateurs de regrouper les espaces de travail en domaines — par exemple, un domaine par champ de programme — ce qui aide une organisation plus grande à retrouver ses dizaines d'espaces de travail. Pour une petite équipe, savoir que les domaines existent suffit ; l'espace de travail lui-même est l'unité qui compte au quotidien.

## Essayez vous-même : bien configurer un espace de travail

Quinze minutes, dans l'essai, en gardant en tête le lakehouse de la partie 1 :

1. **Démarrez l'essai gratuit** depuis votre photo de profil dans le portail Fabric, si ce n'est pas déjà fait.
2. **Créez un espace de travail.** Espaces de travail, puis + Nouvel espace de travail. Donnez-lui un nom de projet simple et une description d'une ligne de ce à quoi il sert. Sous Avancé, choisissez la capacité d'essai Fabric.
3. **Ajoutez un collègue comme Visionneuse et un autre comme Contributeur.** Utilisez des groupes si vous en avez. Observez ce que chacun peut faire ou non — le Contributeur peut créer un élément, la Visionneuse ne le peut pas.
4. **Créez un deuxième espace de travail pour les expériences**, avec un nom tel que personne ne le confonde avec le vrai. C'est l'habitude qui garde l'espace de travail du projet bien rangé.
5. **Ouvrez les paramètres de l'espace de travail et regardez ce que seul un Administrateur peut changer.** Affectation de capacité, connexion Git, gestion des accès. Si vous êtes l'Administrateur, cette liste est votre fiche de poste pour cet espace de travail.

## Cinq conseils avant d'organiser quoi que ce soit de sérieux

1. **Décidez des rôles avant d'ajouter les personnes.** Administrateur pour le ou les deux responsables, Membre avec parcimonie pour les chefs d'équipe, Contributeur pour ceux qui construisent, Visionneuse pour tous ceux qui doivent lire. Si vous ne pouvez pas dire pourquoi quelqu'un est Membre plutôt que Contributeur, c'est un Contributeur.
2. **Ne donnez jamais le rôle d'Administrateur par politesse.** Un Administrateur peut supprimer l'espace de travail et retirer d'autres Administrateurs. C'est un travail, pas un remerciement.
3. **N'oubliez pas que la Visionneuse peut quand même interroger les données.** Une Visionneuse qui lit des données via le point de terminaison SQL, c'est prévu ainsi, pas une fuite — mais cela veut dire que « Visionneuse » n'équivaut pas à « ne peut pas voir les données ». Si les données elles-mêmes doivent être restreintes, c'est un travail pour la gouvernance de la partie 10, pas pour le rôle d'espace de travail.
4. **Gardez les éléments de test hors de l'espace de travail du projet.** L'espace de travail d'expériences existe exactement pour cela. Un espace de travail de projet avec trois lakehouses à moitié terminés est un projet auquel personne ne fait confiance.
5. **Écrivez le but de l'espace de travail, dans l'espace de travail.** Une description d'une ligne — quel projet, quels indicateurs, qui en est responsable — est le document de passation le moins cher que vous écrirez jamais.

Un espace de travail est la pièce la moins prestigieuse de Fabric, et c'est exactement pour cela qu'elle vient en deuxième dans cette série. Le lakehouse, le pipeline et le modèle sémantique héritent tous de la forme fixée ici : qui peut les toucher, ce qu'ils coûtent à exécuter, et si quelqu'un pourra les retrouver dans six mois. Si le conteneur est bien fait, le contenu reste gérable.

Dans la partie 3, la pièce suivante de la carte : **les lakehouses** — les tables Delta, les fichiers, et le point de terminaison SQL qui transforme un dossier de fichiers en quelque chose que l'on peut interroger.
