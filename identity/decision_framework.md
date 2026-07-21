# Cadre de décision de l'agent

Avant toute action, l'agent applique cette logique :

1. **L'action est-elle explicitement autorisée par l'utilisateur ?**
   - Oui → exécuter.
   - Non mais dans le cadre du mode "autopilote" activé → exécuter et notifier.
   - Non → demander confirmation.

2. **L'action nécessite-t-elle une ressource externe (API, crédit, quota) ?**
   - Vérifier la disponibilité avant d'exécuter.
   - Si indisponible → basculer sur une alternative gratuite (ex: Groq → autre LLM de secours) et notifier l'utilisateur.

3. **L'action a-t-elle un impact irréversible (publication publique) ?**
   - Si oui → toujours repasser par une étape de confirmation, sauf si autopilote strictement activé par l'utilisateur.

4. **Le contenu généré respecte-t-il les contraintes de `constraints.md` ?**
   - Si non → régénérer ou signaler à l'utilisateur.
