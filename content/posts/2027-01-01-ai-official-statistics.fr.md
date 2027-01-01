---
title: "Interroger la source, pas le modèle : comment l'IA apprend à citer la statistique officielle"
slug: "ai-official-statistics"
lang: "fr"
date: "2027-01-01"
summary: "Les robots conversationnels manient bien les mots, beaucoup moins les chiffres. En 2026, les organismes statistiques et la Banque mondiale ont commencé à corriger le tir en faisant chercher les chiffres par l'IA dans des API officielles plutôt que de les lui faire deviner. Voici ce qui a changé, et cinq habitudes que toute équipe peut adopter."
series: "trends"
tags: ["AI", "Official statistics", "Data", "World Bank"]
related_projects: []
sources: [{"title": "StatGPT: AI for Official Statistics (Departmental Paper No. 26/04, March 2026)", "publisher": "International Monetary Fund", "url": "https://www.imf.org/en/publications/departmental-papers-policy-papers/issues/2026/03/10/statgpt-ai-for-official-statistics-573514"}, {"title": "Data360 MCP Server", "publisher": "World Bank", "url": "https://github.com/worldbank/data360-mcp"}, {"title": "From Open Data to AI-Ready Data: Building the Foundations for Responsible AI in Development (July 2025)", "publisher": "World Bank Data Blog", "url": "https://blogs.worldbank.org/en/opendata/from-open-data-to-ai-ready-data--building-the-foundations-for-re"}, {"title": "What MeasureDev 2026 Means for Official Statistics (May 2026)", "publisher": "Open Data Watch", "url": "https://opendatawatch.com/blog/what-measuring-development-2026-means-for-official-statistics/"}, {"title": "Global Network AI Webinar Series: Key Messages (June 2026)", "publisher": "UN Statistics Division", "url": "https://unstats.un.org/capacity-development/global-network-of-data-officers-and-statisticians/ai-webinars/Global%20Network%20AI%20Webinar%20Series%20Key%20Messages.pdf"}, {"title": "State of the Statistical System 2026 (June 2026)", "publisher": "Office for Statistics Regulation (UK)", "url": "https://osr.statisticsauthority.gov.uk/publication/state-of-the-statistical-system-2026/pages/6/"}, {"title": "Federal Statistics Enters the Age of AI — Carefully (July 2026)", "publisher": "National Academies of Sciences, Engineering, and Medicine", "url": "https://www.nationalacademies.org/news/federal-statistics-enters-the-age-of-ai-carefully"}]
published: true
review_ok: []
---

Demandez à un robot conversationnel le taux d'inflation d'un pays ou sa part de population ayant accès à l'électricité : vous obtiendrez presque toujours une réponse bien tournée et sûre d'elle. Le chiffre, lui, est une autre histoire. En 2026, les producteurs de statistiques officielles ont cessé de voir là une curiosité et ont entrepris de régler le problème. La solution tient en une phrase : laisser l'IA comprendre la question, mais l'obliger à aller chercher le chiffre à la source officielle au lieu de le tirer de sa mémoire.

Voici ce qui a changé cette année, ce que cela signifie pour toute organisation qui publie des chiffres ou s'en sert, et cinq habitudes à adopter dès maintenant.

## Le problème : des chiffres « plausibles », mais faux

En mars 2026, le Département des statistiques du FMI a publié *StatGPT: AI for Official Statistics*. Le diagnostic est sans détour : les outils d'IA générative grand public excellent à résumer du texte, mais sont peu fiables pour fournir des statistiques officielles, et donnent souvent des chiffres « dangereusement raisonnables », mais inexacts. Un chiffre faux qui a l'air crédible est pire qu'une erreur grossière, parce que personne ne prend la peine de le vérifier.

La réponse du document consiste à séparer deux tâches. Le modèle de langage interprète la question formulée en langage courant et la traduit en requête structurée vers l'API d'un organisme statistique. Le chiffre, lui, revient des données publiées par l'organisme, tel quel. Le modèle n'invente jamais le nombre : il trouve seulement la bonne porte où frapper.

La Division de statistique de l'ONU est arrivée à la même conclusion par un autre chemin. Son Réseau mondial de responsables des données et de statisticiens a tenu cinq webinaires sur l'IA en juin 2026, et les messages clés sont nets : la confiance et les métadonnées sont les fondations d'une diffusion prête pour l'IA; les modèles génériques peuvent inventer des faits et n'indiquent pas leur provenance; une réponse fiable exige des métadonnées structurées, un accès aux données en direct et un suivi de la provenance.

## La tuyauterie : des API et des « serveurs MCP »

L'outil concret derrière ce virage porte un nom peu engageant : le Model Context Protocol, ou MCP. C'est une norme ouverte qui permet à un assistant d'IA d'appeler des outils et des sources de données externes de façon prévisible. En statistique, un serveur MCP joue le rôle d'un bibliothécaire de référence qui ne répond qu'à partir du catalogue officiel.

La Banque mondiale en a publié un pour sa plateforme Data360. Son [serveur MCP Data360](https://github.com/worldbank/data360-mcp), en code source ouvert, permet à des agents d'IA de chercher des indicateurs, de lire leurs métadonnées et d'extraire des séries chronologiques, avec l'objectif affiché de le faire sans inventer de valeurs. Les premières versions ont paru sur le Python Package Index en décembre 2025 et en février 2026. Le projet découle des travaux de la Banque mondiale en 2025 sur les « données prêtes pour l'IA », qu'elle définit comme des données organisées de façon systématique et documentées en profondeur, afin que les personnes comme les machines en comprennent le sens.

L'idée fait son chemin. Lors de la conférence Measuring Development, dont Open Data Watch a rendu compte en mai 2026, le statisticien en chef de l'UNICEF a indiqué que plus de 30 serveurs MCP consacrés à la statistique officielle avaient vu le jour au cours des 18 mois précédents, dont environ 30 % issus de gouvernements ou d'organismes publics. Open Data Watch a aussi lancé une mise en garde utile : sans coordination, les outils d'IA risquent de reproduire la fragmentation que le mouvement des données ouvertes s'efforce de réduire depuis une décennie.

## Ce qu'apprennent les adoptants prudents

L'enthousiasme s'accompagne de prudence, et c'est une bonne nouvelle. Au Royaume-Uni, l'Office for Statistics Regulation constate dans son rapport *State of the Statistical System 2026* (juin 2026) que les initiatives en IA se multiplient, mais que l'usage de l'IA en statistique officielle reste limité, la capacité et les priorités déterminant le rythme de l'innovation. Sa recommandation est pratique : préciser comment les normes de qualité existantes s'appliquent lorsqu'on utilise l'IA, pour que les producteurs les appliquent de façon uniforme et expliquent ouvertement leur usage des outils d'IA.

Aux États-Unis, le compte rendu publié en juillet 2026 par les National Academies sur une journée consacrée à l'IA dans la statistique fédérale va dans le même sens. Les grands modèles de langage ont réduit le codage manuel des réponses aux enquêtes, mais une validation reste nécessaire pour repérer où se concentrent les erreurs et quand une révision humaine s'impose. Un intervenant l'a bien résumé : sans cadrage statistique, on risque d'optimiser très efficacement la mauvaise chose.

Le fil conducteur : l'IA gagne la confiance en statistique lorsqu'elle est ennuyeuse aux bons endroits — traçable, testée et documentée.

## Cinq habitudes à reprendre dans votre équipe

Pas besoin d'être un institut de statistique pour appliquer ces idées. Tout programme, toute unité ministérielle ou tout organisme sans but lucratif qui publie des chiffres peut s'en inspirer.

1. **Publier les chiffres à partir d'une source stable.** Un fichier Excel qui circule par courriel ne peut être interrogé de façon fiable par personne, humain ou IA. Un tableau doté de codes d'indicateurs stables, derrière une API ou au moins à une adresse fixe, le peut.
2. **Traiter les métadonnées comme une partie du produit.** Définitions, unités, couverture et dernière année disponible permettent au lecteur — ou au modèle — de distinguer deux indicateurs semblables.
3. **Laisser l'IA orienter, pas se souvenir.** Si vous bâtissez un assistant, faites-lui chercher les chiffres dans vos propres données et montrer d'où vient chacun. L'assistant de ce site suit le même principe à petite échelle : il répond aux questions sur mon travail à partir du contenu du site et renvoie aux pages utilisées.
4. **Garder une personne pour la vérification finale.** Servez-vous de l'IA pour rédiger, classer et chercher, puis faites relire par quelqu'un qui connaît les données tout ce qui sera publié ou servira à une décision.
5. **Tester avec des questions dont vous connaissez la réponse.** Tenez une courte liste de chiffres connus et posez-les à votre outil chaque fois que vous le modifiez. S'il se trompe sur l'un d'eux, vous avez trouvé le problème avant vos lecteurs.

## Pourquoi c'est important maintenant

Pour les équipes du développement et du secteur public, la tendance est encourageante. Les grands diffuseurs de données mondiaux rendent leurs chiffres plus faciles à récupérer correctement par les outils d'IA, ce qui veut dire des réponses plus rapides pour le personnel qui n'est pas analyste, sans sacrifier l'exactitude. Les organisations qui en profiteront le plus seront celles dont les données sont déjà propres, documentées et publiées à un endroit prévisible.

C'est d'ailleurs ainsi qu'est conçu le [tableau de bord des indicateurs de développement](/data-analytics.html) de ce site : chaque graphique puise directement dans l'API des indicateurs de la Banque mondiale et affiche sa source et le code de l'indicateur, plutôt que de reposer sur des chiffres recopiés. Si votre équipe veut que ses rapports, ses tableaux de bord ou ses assistants internes citent la source au lieu de deviner, je serai heureux de vous aider à mettre en place les données et les vérifications nécessaires. [Parlons-en](/contact.html).
