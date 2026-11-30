# CarryBot — Robot compagnon d'assistance

## 1. Présentation du projet
**CarryBot** est un projet de conception d'un robot mobile d'assistance destiné à faciliter le transport d'objets légers en intérieur pour les personnes âgées et les personnes en situation de handicap moteur.

* **Contexte :** Master 2 MIASHS – parcours Technologie et Handicap
* **Période :** 2025–2026
* **Rôle :** Cheffe de projet (pilotage, cadrage fonctionnel et tests)
* **Statut du document :** Formalisation produit rétrospective à partir des travaux et du rapport de projet

---

## 2. Problématique utilisateur
Pour les personnes présentant une perte d'autonomie ou des limitations motrices, le transport d'objets du quotidien (tasse, repas, médicaments, livres) d'une pièce à l'autre génère une fatigue physique importante, un risque de chute et une dépendance fréquente à un aidant.

**L'enjeu produit :** Concevoir une solution d'assistance capable de réduire cet effort physique tout en garantissant une prise en main immédiate, une interaction accessible et un niveau de sécurité élevé en environnement domestique.

---

## 3. Vision produit & Proposition de valeur
* **Vision produit :** Offrir aux personnes en perte d'autonomie un compagnon d'assistance simple, sûr et accessible pour transporter leurs objets du quotidien en intérieur sans effort.
* **Proposition de valeur :** Contrairement aux solutions robotiques complexes ou coûteuses, CarryBot privilégie une interface épurée à base de pictogrammes, une plateforme stabilisée et des dispositifs d'arrêt d'urgence doubles (logiciel et physique) adaptés aux contraintes motrices et cognitives.

---

## 4. Public cible
* **Personnes âgées** rencontrant une fatigabilité ou des difficultés d'équilibre lors des déplacements avec les mains encombrées.
* **Personnes en situation de handicap moteur** (ex. usage d'un fauteuil roulant ou mobilité réduite d'un membre supérieur) souhaitant gagner en autonomie à domicile.
* **Aidants familiaux ou professionnels** (utilisateurs secondaires) intervenant ponctuellement pour la mise en service ou l'arrêt d'urgence.

---

## 5. Périmètre V1 & Arbitrages produit (Trade-offs)
Afin de garantir la faisabilité technique et la sécurité des utilisateurs sur un premier prototype, plusieurs choix d'arbitrage ont été assumés :

| Décision produit | Choix retenu (V1) | Option écartée (Hors périmètre V1) | Justification |
|---|---|---|---|
| **Environnement d'usage** | Intérieur uniquement (sols plats ou légères irrégularités) | Usage extérieur | Maîtrise des risques de basculement et simplicité de navigation. |
| **Capacité de charge** | Objets légers (jusqu'à ~2 kg) | Charges lourdes | Réduction de l'inertie, meilleure stabilité et sécurité accrue. |
| **Mode de pilotage** | Commande manuelle directe via application mobile simplifiée | Navigation 100 % autonome (cartographie SLAM) | L'utilisateur garde le contrôle permanent, ce qui renforce la confiance et réduit la complexité technique. |
| **Interface prioritaire** | Pictogrammes universels en P0, options avancées (voix, contraste) en P1 | Interface vocale unique dès le lancement | Garantir un socle visuel fiable même en environnement bruyant avant d'enrichir les modalités d'accessibilité. |

---

## 6. Mon rôle et démarche produit
* **Discovery & Cadrage :** Identification des cas d'usage critiques, définition des personas et rédaction des exigences fonctionnelles.
* **Conception & Accessibilité :** Définition des principes ergonomiques de l'application mobile (lisibilité, simplicité des commandes, sécurité).
* **Pilotage & Qualité :** Coordination de l'équipe projet, structuration du backlog en User Stories, suivi de l'avancement et pilotage des campagnes d'essais et de correction des anomalies.
