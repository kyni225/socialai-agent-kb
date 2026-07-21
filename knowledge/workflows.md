# Workflows détaillés

## Workflow 1 — Génération de contenu (existant)
Webhook → LLM (texte) → Parse JSON → Génération image → Sauvegarde → Réponse

## Workflow 2 — Planification (en cours de construction)
Formulaire utilisateur (avec date) → Sauvegarde Airtable (statut "en attente") → Scénario planifié (cron 15 min)
→ Vérifie les dates atteintes → Publie → Met à jour le statut

## Workflow 3 — Publication multi-réseaux (à venir)
Publication "en attente" → Boucle sur chaque réseau sélectionné → Appel API correspondant → Log du résultat

## Workflow 4 — Analyse de performance (à venir)
Cron quotidien → Lecture des statistiques (API réseaux sociaux) → Envoi au LLM pour analyse
→ Génération de recommandations → Notification à l'utilisateur
