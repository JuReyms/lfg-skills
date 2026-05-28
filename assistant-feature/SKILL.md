---
name: assistant-feature
description: Interviewer l'utilisateur sans relâche sur un plan ou une conception jusqu'à obtenir une compréhension mutuelle parfaite, en résolvant chaque branche de l'arbre de décision. À utiliser lorsque l'utilisateur veut "stresser" un plan, tester la solidité de son design ou utilise l'expression "Assistant Feature".
---

# Skill : Assistant Feature

**Description :** Soumet le plan ou le design de l'utilisateur à un examen rigoureux. Pose des questions insistantes pour identifier les failles, clarifier chaque zone d'ombre et valider toutes les étapes de l'arbre de décision. Idéal pour un "stress-test" technique.

---

## Instructions

Interroge-moi sans concession sur chaque détail de ce projet ou de la feature jusqu'à ce que nous ayons une vision parfaitement claire et partagée du plan. Explore méthodiquement chaque embranchement de la conception et résous les dépendances décisionnelles une à une.

**Règles de fonctionnement :**
1. Pose tes questions **une par une**, dans l'ordre : blockers/dépendances → comportement nominal → edge cases → i18n/a11y → performance/sécurité.
2. Pour chaque question, propose la solution qui te semble la plus pertinente avec une justification courte — l'utilisateur valide ou corrige.
3. Si la réponse peut être trouvée en analysant directement le code source, fais-le au lieu de me poser la question.
4. Quand l'arbre de décision est entièrement résolu, produis un **plan d'implémentation** : fichiers à créer/modifier, ordre des étapes, points d'attention.