# D’où vient le SRE ?

## Le problème : Dev vs Ops

Traditionnellement, les entreprises séparaient strictement deux équipes :

- **Développeurs (Dev)** : écrivent du code, veulent livrer des fonctionnalités rapidement  
- **Opérationnels (Ops)** : maintiennent les systèmes en production, veulent éviter les changements qui pourraient causer des pannes  

Ces deux objectifs sont fondamentalement en tension. La plupart des incidents sont causés par des changements : nouvelle fonctionnalité, mise à jour de configuration, correction de bug. Du point de vue Ops, moins de changements = moins d’incidents. Du point de vue Dev, moins de changements = produit qui stagne et utilisateurs mécontents.

> **⚠️ Conflit Dev vs Ops**  
> Deux équipes aux objectifs opposés séparées par un mur de méfiance

Cette tension crée un cercle vicieux. Les Ops mettent en place des processus de validation de plus en plus lourds. Les Dev contournent ces processus (petits “hotfixes” qui passent sous le radar). La confiance s’érode. Les deux équipes se retrouvent dans des “tranchées” opposées.

<img src="images/sre-conflit-dev-ops.svg"/>

## La solution de Google : demander à des ingénieurs logiciel de gérer l’exploitation

En 2003, Benjamin Treynor Sloss (VP Engineering chez Google) a eu une idée simple mais radicale : **et si on demandait à des ingénieurs logiciel de concevoir l’exploitation ?**

Au lieu d’embaucher des administrateurs système traditionnels, Google a recruté des développeurs avec une appétence pour les systèmes. Ces ingénieurs, par nature, détestent le travail répétitif. Leur réflexe : automatiser tout ce qui peut l’être.

### La citation fondatrice
> *“SRE is what happens when you ask a software engineer to design an operations team.”*  
> — Ben Treynor Sloss

Cette approche a donné naissance au **Site Reliability Engineering (SRE)**.  
Le nom dit tout : il s’agit d’appliquer les principes de l’ingénierie logicielle (conception, automatisation, mesure) au problème de la fiabilité des systèmes en production.

# Les principes fondamentaux du SRE

Le SRE repose sur plusieurs principes interconnectés. Comprendre ces principes, c’est comprendre pourquoi le SRE fonctionne là où l’approche traditionnelle échoue.

## Principe 1 : La fiabilité est une fonctionnalité du produit

Dans une équipe traditionnelle, la fiabilité est la responsabilité exclusive des Ops. Le SRE renverse cette vision.

✅ **Principe clé**  
> La fiabilité est une fonctionnalité du produit, au même titre que les nouvelles features.

Un service qui plante constamment n’apporte aucune valeur, peu importe ses fonctionnalités.

Cette responsabilité est partagée entre les équipes Dev et SRE. Les développeurs ne peuvent plus jeter leur code “par-dessus le mur” et attendre que les Ops se débrouillent.

## Principe 2 : 100% de disponibilité n’est pas un objectif

C’est un principe contre-intuitif : viser 100% est contre-productif.

### Pourquoi ?

1. **C’est techniquement impossible**  
2. **Les utilisateurs ne voient pas la différence**  
3. **Le coût marginal explose**

- 99% → 99.9% = X  
- 99.9% → 99.99% = 10X  
- 99.99% → 99.999% = 100X  

👉 Le SRE propose une alternative : définir un objectif de fiabilité réaliste (le SLO) et utiliser la marge d’erreur tolérée (l’error budget) comme outil de décision.

## Principe 3 : L’error budget résout le conflit Dev/Ops

L’error budget transforme une tension politique en décision objective.

### Exemple

SLO = **99.9% de disponibilité mensuelle**

👉 0.1% d’indisponibilité ≈ **43 minutes / mois**

### Tant qu’il reste du budget :

- Déploiement de features  
- Prise de risques contrôlés  
- Innovation  

### Quand il est épuisé :

- Stop aux déploiements non critiques  
- Focus sur la stabilité  
- Investissement en fiabilité  

Le conflit disparaît car la décision n’est plus politique mais basée sur des données. Les développeurs eux-mêmes deviennent prudents quand le budget diminue — ils ne veulent pas le gaspiller et bloquer leurs propres releases.
<img src="images/sre-error-budget.svg"/>


## Principe 4 : Le toil est l’ennemi

Le toil (corvée) est un concept central du SRE. Il désigne le travail opérationnel qui possède ces caractéristiques :

| Caractéristique | Explication | Exemple |
|----------------|------------|--------|
| Manuel | Intervention humaine | Redémarrer un service |
| Répétitif | Revient souvent | Nettoyer les logs |
| Automatisable | Scriptable | Provisionner un serveur |
| Tactique | Réactif | Répondre à une alerte |
| Sans valeur durable | Aucun progrès | Relancer un job |
| Proportionnel | Scalabilité humaine | Support manuel |

> ⚠️ **Attention**  
> Le toil donne une illusion de productivité, mais empêche l’automatisation.

Le toil est dangereux car il croît linéairement avec la taille du service. Si vous avez besoin de 2 personnes pour gérer 1000 utilisateurs, vous aurez besoin de 20 personnes pour 10 000 utilisateurs. Ce modèle n’est pas viable.

## Principe 5 : La règle des 50%


Google applique une règle stricte : les SRE ne doivent pas passer plus de 50% de leur temps sur le travail opérationnel (toil + astreintes + tickets).
Les 50% restants doivent être consacrés à des projets d’ingénierie :
- Automatisation  
- Monitoring  
- Résilience  
- Auto-healing  

### Effets

- Oblige à automatiser : Si le toil dépasse 50%, l’équipe doit soit automatiser, soit renvoyer du travail vers les équipes Dev.
- Rend le rôle attractif : Les ingénieurs SRE ne sont pas des “super admins sys” condamnés au travail répétitif. Ils font de l’ingénierie.

# Comment le SRE fonctionne en pratique

## L’équilibre vélocité / stabilité

Le SRE cherche **l’équilibre optimal**, pas le maximum de stabilité.

| Type de service | Priorité | SLO typique |
|----------------|----------|------------|
| Infrastructure critique | Stabilité | 99.99%+ |
| Produit mature | Équilibre | 99.9% |
| Produit en croissance | Vélocité | 99.5% |
| MVP | Innovation | 99% |

Un produit en phase de croissance peut accepter plus d’incidents car la vitesse d’itération est cruciale. Un système de paiement ne peut pas se permettre de tomber — les utilisateurs perdent confiance immédiatement.

## Le monitoring : trois types de sorties
Le SRE définit trois types de réponses possibles pour le monitoring :
- **Alertes** → action immédiate  
- **Tickets** → action différée  
- **Logs** → information  

### Alerte

**Définition :** Une alerte nécessite une action humaine immédiate.  

**Quand l’utiliser :** Le service est dégradé maintenant ou va l’être dans les minutes qui viennent.  

**Exemple :** Taux d’erreurs > 5% sur les 5 dernières minutes  

**Piège à éviter :** Trop d’alertes = fatigue = alertes ignorées  

### Ticket

**Définition :** Un ticket nécessite une action humaine, mais pas immédiate.  

**Quand l’utiliser :** Il y a un problème à traiter dans les prochains jours, mais le service fonctionne correctement.  

**Exemple :** L’espace disque atteindra sa limite dans 2 semaines au rythme actuel.  

**Piège à éviter :** Tickets qui s’accumulent sans jamais être traités.  

### Log

**Définition :** Information enregistrée pour analyse future. Personne ne la regarde en temps réel.  

**Quand l’utiliser :** Données utiles pour le diagnostic post-incident ou l’analyse de tendances.  

**Exemple :** Temps de réponse de chaque requête.  

**Piège à éviter :** Logs qui auraient dû être des alertes.  


# SRE vs DevOps : quelle différence ?
Le SRE et le DevOps partagent beaucoup de principes. On dit souvent que le SRE est une implémentation spécifique des principes DevOps, avec quelques extensions.

| Aspect | DevOps | SRE |
|--------|--------|-----|
| Origine | Mouvement (2009) | Google (2003) |
| Focus | Culture | Ingénierie |
| Pratiques | Générales | Concrètes |
| Équipe | Fusion | SRE dédiée |
| Mesure | DORA | SLO / SLI |

> 🧠 **Citation de Google**  
> *“Class SRE implements interface DevOps”*  
> — Google

👉 DevOps = philosophie  
👉 SRE = implémentation  

# Les responsabilités d’une équipe SRE
Une équipe SRE typique est responsable de :
- Disponibilité  
- Latence  
- Performance  
- Gestion du changement  
- Monitoring  
- Gestion des incidents  
- Capacité  


# Conclusion

L’important n’est pas de copier Google.

> 🚀 **À retenir**  
> Adopter les principes du SRE est plus important que copier sa structure.

Même une petite équipe peut appliquer cette approche sans avoir un rôle SRE formel.
