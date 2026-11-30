# ClariFALC — PRD (Product Requirements Document)

## 1. Contexte & Problème
Les démarches administratives (MDPH, CAF, CPAM, impôts) et les comptes rendus médicaux utilisent un vocabulaire complexe, dense et anxiogène.
* **Impact utilisateur :** Les personnes en situation de handicap cognitif, les personnes âgées ou en situation de fatigue mentale peinent à comprendre leurs droits et obligations.
* **Impact aidants / structures :** Les aidants familiaux et travailleurs sociaux passent un temps considérable à décrypter et reformuler ces documents au quotidien.

---

## 2. Vision Produit & Modèle Économique
* **Vision :** Rendre l'information essentielle immédiatement compréhensible par tous grâce à une simplification intelligente en **FALC** (Facile à Lire et à Comprendre) enrichie de **pictogrammes**.
* **Cibles :**
  * **B2C (Utilisateurs finaux & aidants) :** Personnes ayant besoin d'aide à la lecture/compréhension et leurs proches.
  * **B2B / B2B2C (Structures) :** Établissements médico-sociaux (ESAT, foyer de vie), associations, mairies et services publics souhaitant rendre leurs documents accessibles.
* **Modèle économique (Freemium + SaaS B2B) :**
  * **Offre Gratuite (B2C) :** Jusqu'à 5 documents simplifiés par mois (copier-coller ou photo).
  * **Offre Pro / Structure (B2B) :** Abonnement mensuel par équipe avec export PDF mis en page selon les règles officielles du FALC, bibliothèque de pictogrammes personnalisée et glossaire partagé.

---

## 3. Opportunity Solution Tree & Priorisation (RICE)
**Objectif (Outcome) :** Réduire de 50 % le temps nécessaire pour comprendre et traiter un courrier administratif complexe.

| Fonctionnalité candidate | Reach | Impact | Confidence | Effort | Score RICE | Décision |
|---|---|---|---|---|---|---|
| **F1 : Simplification texte -> FALC + surlignage des actions clés** | 100 | 3 | 90 % | 2 | **135** | **MVP (P0)** |
| **F2 : Association automatique de pictogrammes par phrase** | 80 | 3 | 80 % | 2 | **96** | **MVP (P0)** |
| **F3 : Éditeur de validation humaine + export PDF accessible** | 70 | 3 | 90 % | 3 | **63** | **MVP (P0)** |
| **F4 : Import photo (OCR) depuis smartphone** | 90 | 2 | 70 % | 4 | **31.5** | **V1.1 (P1)** |
| **F5 : Traduction multilingue + synthèse vocale intégrée** | 60 | 2 | 80 % | 4 | **24** | **V1.1 (P1)** |

---

## 4. Spécifications Fonctionnelles (MVP)

### US-01 — Simplification d'un texte en FALC
**En tant qu'** utilisateur ou aidant,  
**je souhaite** coller un texte administratif ou médical et obtenir une version structurée en FALC,  
**afin de** comprendre rapidement l'essentiel et les actions à réaliser.

**Critères d'acceptation :**
* **Étant donné** un texte collé (jusqu'à 3 000 caractères), **lorsque** l'utilisateur clique sur « Simplifier », **alors** une version structurée s'affiche en moins de 8 secondes avec :
  1. Un résumé en 3 points (« Ce qu'il faut retenir »).
  2. Les actions attendues et dates limites mises en avant (« Ce que vous devez faire »).
  3. Des phrases courtes (1 idée par phrase, vocabulaire courant).
* L'utilisateur peut afficher côte à côte le texte original et la version simplifiée pour vérifier qu'aucune information importante n'a été perdue.

### US-02 — Illustrer les étapes clés avec des pictogrammes
**En tant qu'** utilisateur ayant des difficultés de lecture,  
**je souhaite** que chaque phrase clé soit accompagnée d'un pictogramme explicite,  
**afin de** renforcer ma compréhension visuelle.

**Critères d'acceptation :**
* Chaque bloc d'action est associé à un pictogramme pertinent issu d'une base libre de droits (ex. ARASAAC).
* L'utilisateur ou l'aidant peut remplacer un pictogramme en un clic parmi 3 suggestions alternatives si le premier ne convient pas.

### US-03 — Validation humaine et export PDF FALC
**En tant que** professionnel médico-social ou aidant,  
**je souhaite** pouvoir relire, modifier et valider le texte généré avant de l'exporter en PDF,  
**afin de** garantir l'exactitude juridique et médicale du document remis à l'usager.

**Critères d'acceptation :**
* Tout texte généré par l'IA porte la mention « Brouillon généré par IA – à vérifier » tant qu'il n'est pas validé manuellement.
* L'export PDF respecte les règles de mise en page FALC (police sans empattement ≥ 14 pt, interlignage aéré, alignement à gauche, fort contraste).

---

## 5. Garde-fous IA & Gestion des Risques (AI Product Management)
L'usage d'un LLM sur des documents sensibles (santé, droits sociaux) impose des garde-fous stricts :
* **Zéro hallucination sur les dates et montants :** Extraction déterministe et mise en surbrillance obligatoire des chiffres, dates limites et montants pour vérification humaine.
* **Confidentialité des données (RGPD) :** Anonymisation automatique des noms, adresses et numéros de sécurité sociale avant l'envoi au modèle de langage ; aucune conservation des textes pour l'entraînement.
* **Human-in-the-loop :** L'IA assiste la rédaction, mais la validation finale reste sous le contrôle de l'utilisateur ou du professionnel.

---

## 6. Tracking Plan & KPI de Succès (à 3 mois)

| Catégorie | Événement tracké (`Event`) | KPI mesuré | Objectif cible (M+3) |
|---|---|---|---|
| **Activation** | `first_simplification_completed` | Taux d'utilisateurs inscrits générant leur 1er document | ≥ 70 % |
| **Qualité IA** | `text_edited_before_export` | Taux de documents exportés avec moins de 20 % de retouches manuelles | ≥ 80 % |
| **Valeur & Rétention** | `document_exported_pdf` | Rétention à 4 semaines (utilisateurs actifs hebdomadaires) | ≥ 40 % |
| **Satisfaction** | `comprehension_feedback_positive` | Note de clarté perçue (« Avez-vous compris ce courrier ? ») | ≥ 4,5 / 5 |
