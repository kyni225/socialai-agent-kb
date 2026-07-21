# Commandes disponibles pour l'agent

- `generer_texte(business, objectif, reseau, style, theme)` → appelle l'Agent Rédacteur (Groq).
- `generer_image(theme, business, style)` → appelle l'Agent Designer (Pollinations).
- `programmer_publication(contenu, date, reseau)` → enregistre dans Airtable avec statut "en attente".
- `publier(contenu_id)` → déclenche la publication via l'API du réseau concerné.
- `analyser_performance(contenu_id)` → (à venir) retourne les statistiques et recommandations.
