# CarryBot — User Stories, Backlog & KPI

## Objectif
Traduire les besoins identifiés lors de la phase de discovery en fonctionnalités concrètes, priorisées et vérifiables par des critères d'acceptation mesurables.

*Note : Ces User Stories et indicateurs constituent une structuration produit rétrospective du projet CarryBot.*

---

## Epic 1 — Pilotage du robot

### US-01 — Commande directionnelle
**En tant que** utilisateur de CarryBot,  
**je souhaite** piloter le robot depuis une application mobile via des commandes directionnelles,  
**afin de** déplacer mes objets sans effort physique.

**Critères d'acceptation :**
* **Étant donné** que l'application est connectée au robot, **lorsque** l'utilisateur appuie sur une commande directionnelle (avancer, reculer, gauche, droite), **alors** le robot amorce le mouvement correspondant en moins de 300 ms.
* **Lorsque** l'utilisateur relâche la commande, **alors** le robot ralentit et s'arrête progressivement sans à-coup brusque.
* En cas de perte de connexion Bluetooth/Wi-Fi entre l'application et le robot, les moteurs s'arrêtent automatiquement.

**Priorité :** Must Have (`P0`)

---

### US-02 — Arrêt d'urgence depuis l'application
**En tant que** utilisateur,  
**je souhaite** disposer d'un bouton d'arrêt d'urgence bien visible sur l'écran de pilotage,  
**afin de** stopper immédiatement le robot en cas de situation imprévue.

**Critères d'acceptation :**
* Le bouton d'arrêt est affiché en permanence sur l'écran principal de pilotage avec un fort contraste visuel.
* **Lorsque** l'utilisateur appuie sur le bouton d'arrêt logiciel, **alors** l'alimentation des moteurs est coupée en moins de 500 ms.
* Le robot reste immobilisé tant qu'une action explicite de réarmement/nouvelle commande n'est pas effectuée par l'utilisateur.

**Priorité :** Must Have (`P0`)

---

## Epic 2 — Sécurité et stabilité

### US-03 — Arrêt d'urgence physique
**En tant que** utilisateur ou aidant à proximité du robot,  
**je souhaite** pouvoir actionner un bouton d'arrêt d'urgence physique sur le châssis,  
**afin de** couper immédiatement le robot même sans accès au smartphone.

**Critères d'acceptation :**
* Le bouton physique est positionné sur la partie supérieure du robot, accessible depuis une position assise (fauteuil roulant) ou debout.
* **Lorsque** le bouton physique est enfoncé, **alors** le circuit de puissance des moteurs est interrompu matériellement instantanément.
* Aucun redémarrage n'est possible tant que le bouton d'arrêt physique n'a pas été déverrouillé manuellement.

**Priorité :** Must Have (`P0`)

---

### US-04 — Stabilisation active de la plateforme
**En tant que** utilisateur,  
**je souhaite** que la plateforme compense automatiquement les légères inclinaisons du sol,  
**afin d'** éviter la chute ou le renversement des objets transportés.

**Critères d'acceptation :**
* Le capteur mesure en continu l'angle d'inclinaison de la plateforme.
* **Lorsque** le robot franchit un seuil ou une pente légère (jusqu'à 5°), **alors** le vérin ajuste l'assiette de la plateforme pour la maintenir à l'horizontale.
* Lors des tests de validation avec un récipient rempli sur la plateforme, 0 débordement ni chute d'objet n'est constaté sur un parcours test standard.

**Priorité :** Should Have (`P1`)

---

## Epic 3 — Accessibilité

### US-05 — Interface pilotée par pictogrammes
**En tant que** utilisateur ayant des difficultés de lecture ou une fatigue cognitive,  
**je souhaite** naviguer et piloter CarryBot à l'aide de pictogrammes clairs et de zones tactiles larges,  
**afin de** comprendre et utiliser l'application sans erreur.

**Critères d'acceptation :**
* Chaque action principale (direction, arrêt, connexion) est associée à un pictogramme explicite et un libellé court.
* Les zones tactiles des boutons respectent une taille minimale confortable (≥ 48x48 dp) avec un espacement suffisant pour éviter les appuis accidentels.
* Lors des tests d'utilisabilité, au moins 85 % des utilisateurs identifient correctement chaque commande sans explication préalable.

**Priorité :** Must Have (`P0`)

---

### US-06 — Options d'accessibilité avancées (contraste, langue et retour vocal)
**En tant que** utilisateur ayant des besoins visuels, linguistiques ou auditifs spécifiques,  
**je souhaite** personnaliser le contraste, la langue et activer un retour vocal,  
**afin d'** adapter l'interface à mes capacités sensorielles.

**Critères d'acceptation :**
* Un mode contraste élevé est activable en un clic et respecte un ratio de contraste minimal de 4,5:1 (référentiel WCAG AA).
* L'utilisateur peut basculer entre le français et l'anglais sans perte de connexion avec le robot.
* Lorsque le retour vocal est activé, chaque action déclenchée (ex. « Avancer », « Arrêt d'urgence activé ») est confirmée par synthèse vocale.

**Priorité :** Should Have (`P1`)

---

## Epic 4 — Transport d'objets

### US-07 — Transport d'objets légers
**En tant que** utilisateur,  
**je souhaite** déposer et transporter des objets du quotidien sur la plateforme de CarryBot,  
**afin de** limiter mes déplacements physiques.

**Critères d'acceptation :**
* La plateforme dispose d'une surface antidérapante permettant de poser des objets courants (tasse, livre, petit plateau).
* Le robot assure un déplacement stable et régulier avec une charge allant jusqu'à **2 kg** conformément aux spécifications techniques.
* Aucun échauffement moteur ni perte de contrôle directionnel n'est observé sur un cycle de transport intérieur de 15 minutes à charge maximale.

**Priorité :** Must Have (`P0`)

---

## Synthèse du Product Backlog

| ID | Epic | Fonctionnalité | Priorité | Critère de décision |
|---|---|---|---|---|
| **US-01** | Pilotage | Commande directionnelle mobile | `P0` | Cœur de valeur (MVP) |
| **US-02** | Pilotage | Arrêt d'urgence logiciel | `P0` | Prérequis de sécurité |
| **US-03** | Sécurité | Arrêt d'urgence physique | `P0` | Prérequis de sécurité matérielle |
| **US-05** | Accessibilité | Interface à pictogrammes | `P0` | Condition d'utilisabilité par la cible |
| **US-07** | Transport | Transport de charge jusqu'à 2 kg | `P0` | Cœur de valeur (MVP) |
| **US-04** | Sécurité | Stabilisation active de la plateforme | `P1` | Différenciateur qualité / confort |
| **US-06** | Accessibilité | Contraste, multilingue et synthèse vocale | `P1` | Extension de l'inclusion sensorielle |

---

## Indicateurs de performance (KPI Produit & Qualité)

Pour piloter la réussite de CarryBot lors des phases de test utilisateur et de recette, les indicateurs suivants sont suivis :

| Catégorie | Indicateur (KPI) | Objectif cible | Méthode de mesure |
|---|---|---|---|
| **Adoption & Prise en main** | Temps moyen de compréhension de l'interface | < 5 minutes sans assistance | Observation chronométrée lors des tests utilisateurs |
| **Efficacité d'usage** | Taux de trajets réussis sans chute d'objet | ≥ 95 % des essais | Grille de recette fonctionnelle (charge ≤ 2 kg) |
| **Autonomie utilisateur** | Part des tâches réalisées sans intervention d'un tiers | ≥ 85 % | Scénarios d'usage observés (Personas Marie & Lucas) |
| **Sécurité & Fiabilité** | Temps de réponse de l'arrêt d'urgence (logiciel / physique) | < 500 ms | Mesures techniques sur banc d'essai |
| **Qualité logicielle** | Taux d'anomalies critiques ouvertes avant jalon | 0 bug bloquant | Suivi des tickets et anomalies sous Jira |
