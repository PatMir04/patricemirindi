---
title: "Pourquoi cette requête est-elle lente ? Une liste de contrôle pratique pour optimiser son SQL"
slug: "sql-query-optimisation"
lang: "fr"
date: "2026-12-01"
series: "code"
summary: "Une requête de rapport mensuel qui joint une grande table de paiements ne devrait pas prendre des minutes. Parcourez les quatre vérifications qui règlent la plupart des requêtes SQL lentes : lire le plan d'exécution réel, rendre les prédicats « sargables », indexer pour la requête réellement exécutée et corriger les statistiques périmées."
tags: ["SQL", "T-SQL", "Performance", "Microsoft Fabric"]
related_projects: []
sources: [{"title": "Afficher un plan d'exécution réel", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/sql/relational-databases/performance/display-an-actual-execution-plan"}, {"title": "Créer des index avec des colonnes incluses", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/sql/relational-databases/indexes/create-indexes-with-included-columns"}, {"title": "Statistiques", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/sql/relational-databases/statistics/statistics"}, {"title": "Surveiller les performances avec le Query Store", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"}]
published: true
review_ok: []
---

Chaque équipe de données en connaît une : la requête du rapport mensuel qui prenait quelques secondes et qui prend maintenant des minutes — découverte, en général, cinq minutes avant l'échéance du rapport. Cet article suit un exemple réaliste — un rapport de paiements par district pour un programme social — et les quatre vérifications qui règlent la plupart des requêtes lentes, dans l'ordre où il faut les essayer.

Les deux tables :

| Colonne | Signification |
| --- | --- |
| `payment_id` | Identifiant du paiement (dans `dbo.beneficiary_payments`) |
| `beneficiary_id` | Qui a été payé ; jointure vers `dbo.beneficiaries` |
| `programme_id` | Le programme auquel appartient le paiement |
| `payment_date` | La date du paiement |
| `amount` | Le montant du paiement |
| `status` | `PAID`, `PENDING`, `FAILED` |
| `district` | Le district du bénéficiaire (dans `dbo.beneficiaries`) |

Et le rapport lent : le total payé par district en 2026.

```sql
SELECT b.district,
       SUM(p.amount) AS total_paid,
       COUNT(*)      AS payments
FROM dbo.beneficiary_payments AS p
JOIN dbo.beneficiaries        AS b
  ON b.beneficiary_id = p.beneficiary_id
WHERE YEAR(p.payment_date) = 2026
  AND p.status = 'PAID'
GROUP BY b.district;
```

## Vérification 1 : mesurer avant de changer quoi que ce soit

Optimiser sans mesurer, c'est deviner. Activez les deux diagnostics qui montrent où passent réellement le temps et les lectures, et capturez le plan d'exécution *réel*, pas le plan estimé :

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
-- Exécutez la requête avec « Inclure le plan d'exécution réel » (Ctrl+M dans SSMS)
```

Lisez le plan de droite à gauche et cherchez trois choses : un **balayage** (scan) de la plus grande table (le moteur a lu toutes les lignes), une **recherche par clé** (key lookup) répétée pour un grand nombre de lignes (le moteur a trouvé les lignes par un index, puis est allé chercher chacune dans la table), et tout opérateur où le nombre de lignes estimé est très loin du nombre réel — cet écart signifie que l'optimiseur travaille avec de mauvaises informations, ce qui mène directement à la vérification 4. Notez les valeurs de départ (lectures logiques, temps écoulé) pour que chaque changement soit ensuite prouvé, pas espéré. Sur un système en production, le Query Store fait ce travail en continu et conserve l'historique pour vous.

## Vérification 2 : rendre le prédicat « sargable »

Regardez le filtre : `YEAR(p.payment_date) = 2026`. Envelopper la colonne dans une fonction oblige le moteur à évaluer la fonction pour chaque ligne avant de pouvoir filtrer — aucun index sur `payment_date` ne peut servir à une recherche directe (seek), donc la table est balayée en entier. La correction consiste à écrire la même condition comme un intervalle sur la colonne nue, qu'un index peut parcourir directement :

```sql
WHERE p.payment_date >= '2026-01-01'
  AND p.payment_date <  '2027-01-01'
  AND p.status = 'PAID'
```

Ce motif — un prédicat utilisable comme argument de recherche, dit *sargable* — est la correction la plus fréquente des requêtes lentes. Le même piège se présente sous la forme `CAST(colonne_date AS date)`, `LEFT(code, 3) = 'ABC'`, ou d'une jointure entre colonnes de types de données différents, qui oblige le moteur à convertir un côté ligne par ligne. Gardez les fonctions et les conversions du côté de la *valeur* comparée, jamais du côté de la colonne.

## Vérification 3 : indexer pour la requête réellement exécutée

Avec un filtre sargable, un index peut enfin aider. La requête filtre sur `programme_id` et `payment_date` dans d'autres rapports, joint sur `beneficiary_id`, et lit `amount` et `status`. Un seul index composite peut la servir de bout en bout — les colonnes clés guident la recherche, et `INCLUDE` transporte les colonnes supplémentaires lues par la requête, si bien que le moteur ne retourne jamais à la table :

```sql
CREATE NONCLUSTERED INDEX IX_payments_programme_date
ON dbo.beneficiary_payments (programme_id, payment_date)
INCLUDE (beneficiary_id, amount, status);
```

Un tel index est dit *couvrant* : tout ce qu'il faut à la requête est dans l'index, et les recherches par clé de la vérification 1 disparaissent. Deux réserves. L'ordre compte — mettez d'abord les colonnes filtrées par égalité, puis la colonne d'intervalle. Et chaque index se paie à chaque insertion et mise à jour : indexez pour les requêtes exécutées chaque jour, pas pour toutes celles que quelqu'un pourrait lancer une fois.

## Vérification 4 : corriger les statistiques avant d'accuser le plan

Si le plan estime 1 ligne et en produit en réalité 1 000 000, l'optimiseur a choisi sa stratégie de jointure — boucles imbriquées, fusion ou hachage — à partir d'une fiction. La cause habituelle : des statistiques périmées, dont les histogrammes ne correspondent plus aux données, en général après un gros chargement. Rafraîchissez-les et comparez le plan de nouveau :

```sql
UPDATE STATISTICS dbo.beneficiary_payments;
```

Les statistiques se mettent normalement à jour automatiquement, mais le seuil automatique est proportionnellement élevé sur les très grandes tables : une table de faits peut absorber des millions de nouvelles lignes avant que ses statistiques bougent. Si une requête continue de choisir un mauvais plan pendant que ses données croissent, une maintenance planifiée des statistiques — ou une mise à jour ciblée après chaque gros chargement — est la correction ennuyeuse qui fonctionne. Ce n'est qu'une fois les statistiques justes qu'il vaut la peine de débattre des types de jointure : hachage pour de grands entrants non triés, fusion quand les deux côtés sont déjà triés sur la clé de jointure.

## La liste de contrôle, dans l'ordre

1. **Mesurer.** Plan d'exécution réel et `STATISTICS IO`/`TIME` ; noter les valeurs de départ.
2. **Filtrer de façon sargable.** Aucune fonction sur les colonnes filtrées ou jointes ; des intervalles au lieu de `YEAR()`/`CAST()`.
3. **Indexer avec discernement.** Des index composites et couvrants pour les requêtes récurrentes ; les colonnes d'égalité d'abord.
4. **Rafraîchir les statistiques.** Surtout après de gros chargements ; revérifier les estimations du plan contre les valeurs réelles.
5. **Demander moins.** Pas de `SELECT *` (il neutralise les index couvrants), agréger l'ensemble le plus petit possible, et pré-agréger une énorme table de faits quand la question est à un niveau plus grossier.

La même logique voyage : dans l'entrepôt (Warehouse) et le point de terminaison d'analyse SQL de Microsoft Fabric, comme en Spark SQL, on gère toujours des balayages, des stratégies de jointure et des métadonnées périmées — plus l'asymétrie des données (skew) sur les clés de jointure. Si les requêtes de rapport de votre équipe traînent et que personne ne s'occupe du réglage, c'est exactement le type de travail que je fais avec les équipes de programmes et de données — voyez [ce que je propose](/contact.html), et pour le côté écriture de requêtes du SQL, l'article compagnon sur les [motifs de fonctions fenêtres](/blog/sql-window-function-patterns.html).
