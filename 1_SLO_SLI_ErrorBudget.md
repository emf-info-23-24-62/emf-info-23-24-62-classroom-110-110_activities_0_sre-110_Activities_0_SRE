# SLO, SLI et Error Budgets


Votre service tourne, les métriques sont au vert, et pourtant les utilisateurs se plaignent. Ou l’inverse : une alerte se déclenche à 3h du matin pour un problème que personne n’a remarqué. Ce décalage entre ce que vous mesurez et ce que vos utilisateurs vivent est le symptôme d’un problème fondamental : vous ne mesurez pas les bonnes choses.

Les SLI, SLO et error budgets sont la réponse du SRE à ce problème. Ces trois concepts forment un système cohérent qui aligne les métriques techniques sur l’expérience utilisateur réelle, et transforme les discussions subjectives (“le service est-il assez fiable ?”) en décisions basées sur des données.

## Le problème : mesurer ce qui compte vraiment

### Pourquoi les métriques techniques ne suffisent pas

La plupart des équipes surveillent des métriques d’infrastructure : CPU, mémoire, espace disque, temps de réponse des serveurs. Ces métriques sont utiles pour le diagnostic, mais elles ne répondent pas à la question essentielle : **est-ce que mes utilisateurs sont satisfaits ?**

Un serveur peut afficher 20% de CPU et 2GB de RAM libres tout en servant des pages lentes à cause d’une requête SQL mal optimisée. Inversement, un pic de CPU à 95% pendant un batch nocturne n’affecte personne si aucun utilisateur n’est connecté.

La différence entre “le système fonctionne” et “les utilisateurs sont satisfaits” est au cœur de l’approche SRE. C’est pourquoi Google a développé un vocabulaire précis pour parler de fiabilité : les **SLI**, **SLO**, **SLA** et **error budgets**.

### La hiérarchie SLI → SLO → SLA

Ces trois termes sont souvent confondus. Voici leur relation :

| Terme | Signification | Question à laquelle il répond | Exemple |
|------|--------------|------------------------------|---------|
| SLI | Service Level Indicator | Que mesure-t-on ? | Pourcentage de requêtes réussies |
| SLO | Service Level Objective | Quel niveau vise-t-on ? | 99.9% de succès sur 30 jours |
| SLA | Service Level Agreement | Quelles conséquences si on échoue ? | Crédit de 10% si < 99.5% |

Le SLI est la métrique brute. Le SLO est l’objectif interne. Le SLA est l’engagement contractuel externe. Ils forment une pyramide où chaque niveau dépend du précédent.

<img src="images/sli-slo-sla.svg"/>

🚀SLO vs SLA : la marge de sécurité
 > Le SLO interne doit toujours être plus strict que le SLA externe. Si votre SLA promet 99.5% de disponibilité, visez un SLO de 99.9%. Cette marge vous donne le temps de réagir avant de violer vos engagements contractuels.


## SLI : mesurer l’expérience utilisateur
### Qu’est-ce qu’un bon SLI ?
Un SLI (Service Level Indicator) est une métrique quantitative qui mesure un aspect de la qualité de service telle que perçue par l’utilisateur. Le mot “perçue” est crucial : un SLI ne mesure pas ce que fait votre infrastructure, mais ce que vit votre utilisateur.

Google recommande d’exprimer les SLI sous forme de ratio :

 > SLI = (nombre d'événements "bons") / (nombre total d'événements)

Cette formule présente plusieurs avantages. Le résultat est toujours entre 0% et 100%, ce qui facilite la compréhension et la comparaison. Elle s’adapte naturellement au calcul de l’error budget. Et elle permet d’utiliser les mêmes outils d’analyse pour tous les SLI.

### Les quatre types de SLI
Selon le type de système, différents SLI sont pertinents :

La disponibilité : Proportion de requêtes qui aboutissent à une réponse valide.
 > requêtes réussies / total requêtes

La latence : Proportion de requêtes servies en dessous d’un seuil de temps acceptable.
 > requêtes < seuil / total requêtes

La fraicheur : Proportion de données servies qui sont à jour selon un seuil défini.
 > données à jour / total données servies

L'exactitude : Proportion de réponses qui sont correctes.
 > réponses correctes / total réponses

### Où mesurer les SLI
L’emplacement de la mesure influence sa précision :

| Point de mesure | Avantages | Inconvénients |
|----------------|----------|--------------|
| Logs serveur | Facile à mettre en place | Ne voit pas les requêtes qui n’atteignent pas le serveur |
| Load balancer | Plus proche de l’utilisateur | Ne capture pas les problèmes réseau client |
| Instrumentation client | Mesure l’expérience réelle | Complexe à implémenter, données incomplètes |
| Monitoring synthétique | Reproductible, contrôlé | Ne représente pas le trafic réel |

⚠️ Mesurer uniquement côté serveur vous fait manquer tous les problèmes entre le serveur et l’utilisateur : DNS, CDN, réseau, navigateur. Si possible, combinez plusieurs points de mesure.


### Bonnes pratiques pour les SLI
**Peu mais pertinents** : 2 à 5 SLI par service suffisent. Trop de SLI dilue l’attention et complique les décisions.

**Centrés utilisateur** : Chaque SLI doit répondre à la question “est-ce que l’utilisateur a obtenu ce qu’il voulait ?”. Si un SLI ne reflète pas l’expérience utilisateur, il n’a pas sa place.

**Mesurables en continu** : Un SLI qu’on ne peut calculer qu’une fois par semaine est inutile pour piloter les décisions quotidiennes.

**Standardisés** : Utilisez les mêmes définitions et agrégations pour tous vos services. Cela facilite la comparaison et l’outillage.


## SLO : définir les objectifs de fiabilité

### Qu’est-ce qu’un SLO ?
Un SLO (Service Level Objective) est une valeur cible pour un SLI sur une période donnée. Il répond à la question : “Quel niveau de fiabilité est suffisant pour nos utilisateurs ?”
Un SLO se compose de trois éléments :

| Élément | Description | Exemple |
|--------|------------|--------|
| SLI | La métrique mesurée | Disponibilité (requêtes réussies / total) |
| Cible | Le pourcentage visé | 99.9% |
| Fenêtre | La période de mesure | 30 jours glissants |

L’énoncé complet devient : “99.9% des requêtes doivent réussir sur une fenêtre glissante de 30 jours.”

### Pourquoi 100% n’est pas un bon objectif

Il est tentant de viser 100% de disponibilité. C’est une erreur pour trois raisons :

**C’est techniquement impossible.** Même les systèmes les mieux conçus subissent des pannes. Matériel défaillant, erreurs humaines, catastrophes naturelles, bugs logiciels — l’indisponibilité est inévitable.

**C’est économiquement irrationnel.** Passer de 99% à 99.9% coûte cher. Passer de 99.9% à 99.99% coûte beaucoup plus cher. Passer de 99.99% à 99.999% coûte astronomiquement cher. À un moment, l’investissement ne vaut plus le bénéfice marginal.

**C’est imperceptible pour l’utilisateur.** Entre 99.99% et 99.999%, l’utilisateur ne fait pas la différence. Son propre réseau WiFi, son opérateur mobile, son navigateur introduisent plus d’instabilité que votre service.

### Les 'nines' de disponibilité

| SLO | Indisponibilité/mois | Indisponibilité/an |
|-----|---------------------|--------------------|
| 99% (deux 9s) | 7.3 heures | 3.65 jours |
| 99.9% (trois 9s) | 43 minutes | 8.76 heures |
| 99.99% (quatre 9s) | 4.3 minutes | 52.6 minutes |
| 99.999% (cinq 9s) | 26 secondes | 5.26 minutes |

### Choisir la bonne fenêtre de mesure

La fenêtre de mesure influence le comportement du SLO :

**Fenêtre glissante (recommandé)** : “Les 30 derniers jours”. Plus proche de l’expérience utilisateur — un incident majeur le dernier jour du mois ne “disparaît” pas le lendemain.

**Fenêtre calendaire** : “Ce mois-ci”. S’aligne sur les cycles business et les reportings, mais peut créer des comportements pervers (prendre des risques en début de période, geler tout en fin de période).

Google recommande une fenêtre glissante de 4 semaines (28 jours). Elle contient toujours le même nombre de week-ends, ce qui évite les variations liées aux patterns de trafic hebdomadaires.

### SLO par type de service

Le bon niveau de SLO dépend du contexte :

| Type de service | SLO typique | Justification |
|-----------------|-----------|--------------|
| Paiements, authentification | 99.99%+ | Perte de confiance immédiate si indisponible |
| Application grand public | 99.9% | Équilibre vélocité/stabilité |
| Outil interne | 99.5% | Utilisateurs captifs, plus tolérants |
| Prototype / MVP | 99% | Vélocité prime sur la stabilité |


## Error Budget : l’arbitre objectif

### Qu’est-ce qu’un error budget ?

L’error budget est la quantité d’indisponibilité tolérée par le SLO. C’est l’écart entre 100% et votre objectif.

> Error Budget = 100% - SLO

Avec un SLO de 99.9% sur 30 jours :

- Error budget = 0.1%
- En temps : 30 jours × 24h × 60min × 0.1% = 43.2 minutes
- En requêtes (si 1M requêtes/mois) : 1000 requêtes peuvent échouer

### L’error budget comme outil de décision

L’error budget transforme une tension subjective (Dev veut livrer, Ops veut stabilité) en mécanisme de décision objectif.
<img src="images/error-budget-cycle.svg"/>

- Budget disponible → Innovation autorisée

Tant qu’il reste de l’error budget, l’équipe peut déployer des features, expérimenter, prendre des risques calculés. L’erreur est normale et attendue.

- Budget consommé → Focus stabilité

Quand l’error budget est épuisé, les déploiements non-critiques sont suspendus. L’équipe se concentre sur la correction des problèmes, l’amélioration des tests, l’automatisation.

- Budget reconstruit → Retour à la normale

À mesure que le temps passe sans incident, le budget se reconstitue (fenêtre glissante). L’équipe peut reprendre les déploiements.

### Politiques d’error budget

Un error budget sans politique d’application est inutile. Documentez clairement ce qui se passe quand le budget est épuisé :

Actions courantes :

- Gel des déploiements de features (corrections de bugs autorisées)
- Priorisation des tickets de fiabilité
- Revue post-incident obligatoire
- Temps d’ingénierie dédié à l’automatisation

Qui décide :

- Le product owner peut demander une exception pour un déploiement critique
- L’équipe SRE/Ops a le pouvoir de refuser
- Un escalade vers le management tranche les conflits

⚠️ L'error budget n'est pas une punition.
L’error budget épuisé n’est pas un échec. C’est une information : le système a atteint la limite de risque acceptable. Utilisez ce moment pour investir dans la fiabilité, pas pour chercher des coupables.

### Calculer la consommation d’error budget

Pour chaque incident, vous pouvez calculer son “coût” en pourcentage d’error budget :

Coût incident = (erreurs causées / budget total) × 100

Exemple : SLO de 99.9% sur 1 million de requêtes/mois

- Budget = 1000 requêtes peuvent échouer
- Incident cause 300 erreurs
- Coût = 300/1000 × 100 = 30% du budget mensuel

Cette métrique permet de prioriser : les incidents qui consomment le plus de budget méritent le plus d’attention dans les postmortems.


## SLA : l’engagement contractuel

### SLA vs SLO

Le SLA (Service Level Agreement) est un contrat avec vos utilisateurs. Il inclut des conséquences (généralement financières) en cas de non-respect.

| Aspect | SLO | SLA |
|--------|-----|-----|
| Nature | Objectif interne | Engagement externe |
| Public | Équipe technique | Clients, contrats |
| Conséquences | Priorisation du travail | Pénalités, crédits |
| Niveau | Plus strict | Plus permissif |

Un SLA bien conçu est moins strict que le SLO interne. Si votre SLO est de 99.9% et votre SLA de 99.5%, vous avez une marge pour réagir avant de devoir compenser vos clients.

### Exemple de SLA typique

| Disponibilité mensuelle | Crédit |
|------------------------|--------|
| ≥ 99.5% | Aucun |
| 99.0% - 99.5% | 10% |
| 95.0% - 99.0% | 25% |
| < 95.0% | 50% |
