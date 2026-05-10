# Observabilité : logs et métriques

Il est 3h du matin. Votre téléphone sonne. Un client VIP signale que ses paiements échouent depuis une heure. Vous ouvrez vos dashboards : CPU normal, mémoire normale, taux d’erreur global à 0.3%. Tout semble vert. Pourtant, quelque chose ne va pas.

Vous passez les deux heures suivantes à fouiller dans les logs de six services différents, à deviner quel appel a échoué, à reconstituer le parcours de la requête comme un archéologue recolle les tessons d’une poterie brisée. À 5h du matin, vous trouvez enfin : un timeout sur l’API bancaire, déclenché uniquement pour les montants supérieurs à 500€ - parce qu’un contrôle anti-fraude externe était en panne.

Ce scénario illustre parfaitement la différence entre monitoring et observabilité. Votre monitoring vous disait que tout allait bien. Mais votre système n’était pas observable : vous ne pouviez pas comprendre son comportement réel en analysant ses sorties.

## Monitoring vs Observabilité : deux approches différentes

Ces deux termes sont souvent confondus ou utilisés comme synonymes. Ils désignent pourtant des approches fondamentalement différentes face aux systèmes complexes.

| Aspect | Monitoring | Observabilité |
|--------|-----------|---------------|
| Question | ”Est-ce que X dépasse le seuil Y ?" | "Pourquoi le système se comporte-t-il ainsi ?" |
| Approche | Questions prédéfinies | Questions ad-hoc, exploration |
| Force | Détecter les problèmes connus | Diagnostiquer les problèmes inconnus |
| Limite | Ne voit que ce qu’on lui demande | Nécessite instrumentation riche |
| Analogie | Voyants du tableau de bord | Diagnostic OBD complet |

### Le monitoring répond aux questions connues

Le monitoring traditionnel fonctionne sur un principe simple : vous décidez à l’avance ce que vous voulez surveiller, vous posez des seuils, et vous êtes alerté quand ces seuils sont dépassés. C’est une approche par questions prédéfinies.

Quand vous configurez une alerte “CPU > 90%”, vous demandez au système de répondre à une question que vous avez formulée en amont : “Est-ce que le CPU dépasse 90% ?”. Le monitoring excelle pour détecter les problèmes connus : ceux que vous avez anticipés et pour lesquels vous avez prévu des seuils.

Mais le monitoring atteint ses limites face à l’inattendu. Quand un utilisateur dit “c’est lent” et que tous vos indicateurs sont au vert, le monitoring ne vous aide pas. Il ne sait répondre qu’aux questions que vous lui avez apprises.

### L’observabilité permet de poser des questions nouvelles

L’observabilité répond à une question différente : “Pourquoi le système se comporte-t-il ainsi ?”. Un système est observable si vous pouvez comprendre son état interne simplement en analysant ce qu’il produit - ses sorties - sans avoir besoin de modifier son code ni de le redéployer.

Le terme vient de la théorie du contrôle : un système est “observable” si son état interne peut être déduit de ses sorties externes. En ingénierie logicielle, cela se traduit par la capacité à investiguer des problèmes que vous n’aviez pas anticipés.

Reprenons le scénario d’ouverture. Avec un système observable, vous auriez pu partir du symptôme utilisateur (“paiements échoués pour ce client”), filtrer les traces de ce client spécifique, voir immédiatement quel service posait problème, puis plonger dans les logs de ce service pour comprendre la cause. Au lieu de deux heures de fouille archéologique, quelques minutes d’investigation structurée.

### Analogie

Imaginez votre voiture. Le monitoring, ce sont les voyants du tableau de bord : ils vous alertent quand quelque chose dépasse un seuil (température moteur, niveau d’huile). L’observabilité, c’est le diagnostic OBD : il vous permet de comprendre pourquoi le moteur chauffe, même pour des problèmes que le constructeur n’avait pas prévus dans ses voyants.

## Les deux piliers de l’observabilité

L’observabilité moderne repose sur deux types de données complémentaires. Chacun apporte une perspective différente sur le comportement du système, et c’est leur combinaison qui permet une compréhension complète.

| Pilier | Rôle | Force | Faiblesse |
|--------|------|-------|-----------|
| Logs | Récit détaillé des événements | Debugging, audit, conformité | Volume énorme, coût de stockage |
| Métriques | Vue d’ensemble agrégée | Tendances, alertes, dashboards | Pas de détail individuel |

<img src="images/observabilite-3-piliers.svg"/>

### Premier pilier : les Logs, le récit détaillé

Les logs sont des enregistrements d’événements horodatés. Ils racontent ce qui s’est passé dans le système, événement par événement, comme un journal de bord.

Un log bien structuré ressemble à ceci :
```json
{
  "timestamp": "2026-01-10T14:32:15.123Z",
  "level": "ERROR",
  "service": "payment-api",
  "trace_id": "abc123",
  "user_id": "usr_456",
  "message": "Payment failed",
  "error_code": "CARD_DECLINED",
  "amount": 99.99,
  "currency": "EUR"
}
```
Chaque champ apporte du contexte. Le timestamp vous dit **quand**. Le service vous dit **où**. Le trace_id vous permet de relier ce log aux autres événements de la même requête. Les champs métier (amount, currency) vous donnent le contexte nécessaire pour comprendre l’impact.

Les logs brillent pour le **debugging détaillé**. Quand vous savez qu’il y a un problème quelque part, les logs vous racontent l’histoire complète de ce qui s’est passé. Ils sont également indispensables pour l’audit et la conformité. Preuve de qui a fait quoi, et quand.

Mais les logs ont des faiblesses. Leur volume peut devenir énorme. Une application moderne peut générer des gigaoctets de logs par jour. Leur coût de stockage explose rapidement. Et surtout, les logs bruts sont difficiles à agréger : “Combien d’erreurs de paiement avons-nous eu cette semaine ?” est une question pénible à répondre en parcourant des millions de lignes de texte.

⚠️ Des logs en texte libre (“Error: payment failed for user John”) sont presque inutiles à grande échelle. Sans format structuré, vous ne pouvez ni filtrer ni agréger. Adoptez JSON avec des champs standardisés dès le départ - le refactoring ultérieur est coûteux.

### Deuxième pilier : les Métriques, la vue d’ensemble

Les métriques sont des mesures numériques agrégées dans le temps. Là où les logs racontent des histoires individuelles, les métriques donnent une vue d’ensemble : combien de requêtes, quel temps de réponse moyen, quel taux d’erreur.

Une métrique se présente généralement ainsi :
```json
http_requests_total{service="payment-api", status="500"} 142
http_request_duration_seconds{service="payment-api", quantile="0.99"} 2.3
```

Le premier exemple compte le nombre total de requêtes ayant retourné un code 500. Le second mesure le temps de réponse au 99e percentile — 2.3 secondes signifie que 99% des requêtes sont traitées en moins de 2.3 secondes.

Les métriques existent en trois grandes familles. Les **counters** ne font qu’augmenter : requêtes totales, erreurs cumulées, octets transférés. Les **gauges** montent et descendent : mémoire utilisée, connexions actives, température. Les **histogrammes** capturent la distribution : ils permettent de calculer percentiles et moyennes.

Les métriques brillent pour les **tendances** et les **alertes**. “Le taux d’erreur augmente-t-il ?” est une question triviale avec des métriques, impossible avec des logs seuls. Leur volume de données reste maîtrisé - quelques milliers de séries temporelles au lieu de millions de lignes de logs.

Mais les métriques ne racontent pas le pourquoi. Elles vous disent “5% d’erreurs” mais pas “pourquoi ces erreurs”. Et elles perdent le détail individuel. Vous ne pouvez pas retrouver la requête spécifique qui a échoué pour un client donné.

## Stratégie d’observabilité

Face à un nouveau système, par où commencer ? Comment implémenter mon observabilité ? 2 Frameworks sont décrits ci-dessous pour vous guider.

### Le modèle RED pour les services

Pour tout service orienté requêtes — une API, un microservice, un endpoint — mesurez trois choses. Le Rate : combien de requêtes par seconde. Les Errors : quel pourcentage échoue. La Duration : combien de temps prennent-elles.

Ces trois métriques suffisent à détecter la plupart des problèmes de service. Une chute du Rate peut indiquer un problème en amont. Une hausse des Errors signale une régression. Une hausse de la Duration prédit une saturation imminente.

| Signal | Description | Exemple |
|--------|-------------|---------|
| Rate | Nombre de requêtes | 1200 req/min |
| Errors | Pourcentage d’erreurs | 2% de réponses 500 |
| Duration | Temps de réponse | p95 = 350ms |

### Le modèle USE pour les ressources

Pour les ressources système — CPU, mémoire, disque, réseau — mesurez trois choses. L’Utilization : quel pourcentage de la capacité est utilisé. La Saturation : y a-t-il du travail en attente. Les Errors : y a-t-il des erreurs matérielles.

Un CPU à 75% d’utilisation avec une queue de scheduling vide est sain. Le même CPU avec une queue qui s’allonge est saturé, même si l’utilisation ne semble pas critique.

| Signal | Description | Exemple |
|--------|-------------|---------|
| Utilization | Niveau d’utilisation de la ressource | CPU à 75% |
| Saturation | Travail en attente / file d’attente | Load average élevé |
| Errors | Erreurs système ou matérielles | Erreurs disque |

## Les bonnes pratiques au quotidien

L’observabilité n’est pas un projet qu’on installe une fois. C’est une discipline qui s’intègre au développement quotidien.

Pour les logs, adoptez un format structuré (JSON) avec un schéma cohérent dès le premier jour. Incluez systématiquement le trace_id pour permettre la corrélation. Utilisez les niveaux de log correctement : ERROR pour les erreurs, pas pour les avertissements. Échantillonnez les logs DEBUG en production. Ils sont utiles pour le développement, coûteux à stocker à l’échelle.

Pour les métriques, respectez la cardinalité comme règle d’or. Utilisez les percentiles (p50, p90, p99) plutôt que la moyenne. La moyenne cache les valeurs extrêmes qui impactent les utilisateurs. Nommez de façon cohérente : http_request_duration_seconds plutôt que api_latency_ms. Alertez sur les symptômes (latence utilisateur élevée) plutôt que sur les causes (CPU élevé).

## Ce qu’il faut retenir

L’observabilité n’est pas une collection d’outils. C’est une propriété du système qui se conçoit dès l’architecture.

Le monitoring répond aux questions que vous avez anticipées. L’observabilité vous permet de répondre à des questions que vous n’aviez pas prévues.

Les deux piliers (logs, métriques) apportent chacun une perspective différente.

La cardinalité est le facteur de coût à surveiller. Les valeurs illimitées (user_id, request_id) vont dans les logs, pas dans les labels de métriques.

Un système observable vous permet de passer de “c’est lent” à “la cause racine est X” en minutes, pas en heures. C’est la différence entre dormir la nuit et passer des heures à reconstituer des puzzles à 3h du matin.
