# CarryBot — Personas & Parcours Utilisateurs

## Objectif
Les personas permettent d'ancrer les décisions produit dans les réalités physiques, cognitives et environnementales des utilisateurs cibles de CarryBot. Ils guident la priorisation des fonctionnalités et les choix d'accessibilité.

*Note : Les profils de Marie et Lucas sont issus du rapport de projet Master 2 MIASHS. Les scénarios d'usage, hypothèses produit et parcours ci-dessous constituent une formalisation complémentaire orientée Product Management.*

---

## Persona 1 — Marie, 75 ans, retraitée vivant seule en appartement
* **Contexte de vie :** Vit dans un appartement de plain-pied. Se déplace lentement et fatigue vite lorsqu'elle doit porter des objets entre la cuisine et le salon.
* **Objectif principal :** Conserver son autonomie au quotidien tout en évitant les pertes d'équilibre liées au port d'objets.
* **Scénario d'usage type :** À l'heure du déjeuner, Marie prépare un plateau léger (assiette, verre d'eau, médicaments) dans sa cuisine et souhaite l'acheminer jusqu'à son fauteuil au salon sans faire plusieurs allers-retours.
* **Frictions actuelles :**
  * Difficulté à marcher tout en tenant un objet à deux mains.
  * Appréhension face aux applications numériques complexes ou aux petits textes.
  * Crainte que le robot ne renverse son verre ou ne percute un meuble.
* **Besoins clés :**
  * Commandes visuelles très simples et lisibles.
  * Déplacement fluide avec maintien stable de la charge.
  * Possibilité d'arrêter le robot instantanément en cas d'hésitation.

---

## Persona 2 — Lucas, 30 ans, actif en fauteuil roulant manuel
* **Contexte de vie :** Travaille à domicile et utilise un fauteuil roulant manuel. Ses deux mains sont mobilisées lorsqu'il propulse son fauteuil.
* **Objectif principal :** Déplacer des objets du quotidien d'une pièce à l'autre sans dépendre d'un tiers ni poser les objets sur ses genoux.
* **Scénario d'usage type :** Lucas souhaite transporter son ordinateur portable, une bouteille d'eau ou des dossiers de son bureau vers son salon tout en gardant les mains libres pour manœuvrer son fauteuil.
* **Frictions actuelles :**
  * Impossibilité de transporter des objets fragiles ou encombrants tout en se déplaçant.
  * Besoin d'une interface utilisable d'une seule main ou avec des zones tactiles larges.
  * Exigence d'un contrôle réactif et d'un bouton d'arrêt physique accessible à hauteur de fauteuil.
* **Besoins clés :**
  * Pilotage précis et réactif depuis son smartphone.
  * Plateforme stable capable de supporter jusqu'à 2 kg sans glissement.
  * Double sécurité d'arrêt (application + bouton physique accessible).

---

## Hypothèses produit à valider
1. **Hypothèse d'adoption :** Une interface limitée aux commandes directionnelles essentielles représentées par des pictogrammes permet une prise en main autonome en moins de 5 minutes, même pour un utilisateur peu familier du numérique.
2. **Hypothèse de sécurité :** L'association d'un arrêt d'urgence logiciel et d'un bouton physique réduit l'anxiété d'utilisation et prévient les incidents domestiques.
3. **Hypothèse de valeur :** La stabilisation active de la plateforme permet de transporter des objets courants (jusqu'à 2 kg) sans chute ni renversement lors des phases d'accélération ou de freinage.

---

## Parcours utilisateur cible (Flux nominal)
1. **Préparation :** L'utilisateur place l'objet léger (≤ 2 kg) sur la plateforme stabilisée de CarryBot.
2. **Connexion & Lancement :** L'utilisateur ouvre l'application mobile (interface simplifiée à pictogrammes).
3. **Pilotage :** L'utilisateur actionne les commandes directionnelles pour guider CarryBot jusqu'à la pièce souhaitée.
4. **Sécurisation (si besoin) :** En cas d'obstacle ou d'imprévu, l'utilisateur déclenche l'arrêt via l'application ou le bouton physique.
5. **Récupération :** Une fois le robot à l'arrêt complet, l'utilisateur récupère son objet en toute sécurité.

---

## Synthèse des besoins & Implications produit

| Besoin utilisateur | Niveau de priorité | Implication directe sur le produit |
|---|---|---|
| Transport d'objets légers (≤ 2 kg) | Critique (P0) | Dimensionnement mécanique et essais de charge dédiés. |
| Commandes simples et visuelles | Critique (P0) | Interface mobile épurée basée sur des pictogrammes explicites. |
| Arrêt d'urgence immédiat (logiciel + physique) | Critique (P0) | Priorisation de la sécurité active avant les fonctionnalités secondaires. |
| Stabilisation de la plateforme | Élevé (P1) | Intégration d'un capteur d'inclinaison et d'un vérin correcteur. |
| Personnalisation de l'accessibilité (contraste, voix, langue) | Élevé (P1) | Déploiement en seconde vague pour élargir l'inclusion sensorielle. |
