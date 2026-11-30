# CarryBot — User Stories

## Objectif

Transformer les besoins utilisateurs en fonctionnalités concrètes et testables.

Ces User Stories constituent une formalisation rétrospective des exigences du projet CarryBot, selon une approche Product Owner.

## Epic 1 — Pilotage du robot

### US-01 — Commande directionnelle

**En tant que** utilisateur de CarryBot,  
**je souhaite** piloter le robot depuis une application mobile,  
**afin de** contrôler ses déplacements sans effort physique important.

**Critères d'acceptation :**
- L'application propose des commandes directionnelles.
- L'utilisateur peut commander les déplacements du robot.
- Le robot reçoit et exécute les commandes.
- L'utilisateur conserve le contrôle manuel du déplacement.

**Priorité :** Must Have (P0)

### US-02 — Arrêt d'urgence depuis l'application

**En tant que** utilisateur,  
**je souhaite** pouvoir arrêter le robot depuis l'application,  
**afin de** garantir ma sécurité en cas de situation imprévue.

**Critères d'acceptation :**
- Un contrôle d'arrêt est accessible dans l'application.
- L'activation de l'arrêt interrompt les moteurs.
- Le robot ne reprend pas son déplacement sans nouvelle commande.

**Priorité :** Must Have (P0)

## Epic 2 — Sécurité et stabilité

### US-03 — Arrêt d'urgence physique

**En tant que** utilisateur ou personne présente à proximité du robot,  
**je souhaite** disposer d'un bouton d'arrêt physique,  
**afin de** pouvoir interrompre immédiatement son fonctionnement.

**Critères d'acceptation :**
- Le bouton d'urgence est physiquement accessible.
- Son activation interrompt la puissance des moteurs.
- Le système passe dans un état sécurisé.

**Priorité :** Must Have (P0)

### US-04 — Stabilisation de la plateforme

**En tant que** utilisateur,  
**je souhaite** que la plateforme maintienne les objets en position stable,  
**afin de** limiter les risques de chute pendant le déplacement.

**Critères d'acceptation :**
- Le système mesure l'inclinaison de la plateforme.
- Le vérin permet de corriger son inclinaison.
- La stabilisation est évaluée pendant les essais techniques.

**Priorité :** Should Have (P1)

## Epic 3 — Accessibilité

### US-05 — Interface avec pictogrammes

**En tant que** utilisateur ayant des difficultés avec les interfaces complexes,  
**je souhaite** utiliser des pictogrammes et des commandes simplifiées,  
**afin de** comprendre facilement comment piloter CarryBot.

**Critères d'acceptation :**
- Les commandes principales sont représentées visuellement.
- Les pictogrammes sont compréhensibles.
- Les commandes sont facilement identifiables.

**Priorité :** Must Have (P0)

### US-06 — Options d'accessibilité

**En tant que** utilisateur ayant des besoins spécifiques,  
**je souhaite** disposer d'options d'accessibilité (contraste, langue et retour vocal),  
**afin de** adapter l'interface à mes capacités et préférences.

**Critères d'acceptation :**
- L'interface propose des options de contraste.
- Une option de langue est disponible.
- Une fonctionnalité de synthèse vocale est prévue.

**Priorité :** Should Have (P1)

## Epic 4 — Transport d'objets

### US-07 — Transport d'objets légers

**En tant que** utilisateur,  
**je souhaite** transporter des objets légers sur la plateforme de CarryBot,  
**afin de** réduire mes déplacements et mes efforts physiques.

**Critères d'acceptation :**
- L'objet peut être placé sur la plateforme.
- Le robot peut transporter une charge dans la limite prévue par les spécifications (objectif : environ 2 kg).
- La stabilité de la charge est évaluée pendant les essais.

**Priorité :** Must Have (P0)

---

## Synthèse du backlog initial

| ID | Fonctionnalité | Priorité |
|---|---|---|
| US-01 | Pilotage manuel | P0 |
| US-02 | Arrêt logiciel | P0 |
| US-03 | Arrêt physique | P0 |
| US-04 | Stabilisation | P1 |
| US-05 | Pictogrammes | P0 |
| US-06 | Accessibilité | P1 |
| US-07 | Transport d'objets | P0 |

**Légende :**
- P0 : fonctionnalité prioritaire.
- P1 : fonctionnalité importante, à planifier ensuite.

*Ces priorités constituent une proposition de priorisation produit rétrospective, et non le planning historique du projet.*
