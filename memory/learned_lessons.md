# Leçons apprises

- Toujours vérifier la disponibilité régionale d'une API gratuite avant de construire dessus (cas Gemini).
- Ne jamais partager de clé API en clair ; la régénérer immédiatement si cela arrive par erreur.
- Bien distinguer, dans Make, la variable "content" du message LLM (texte brut) et les champs extraits après un
  "Parse JSON" (texte/slogan/hashtags/cta séparés) — erreur fréquente de confondre les deux dans les étapes suivantes.
- Insister sur un prompt strict ("pas de balises markdown, uniquement le JSON") réduit largement les erreurs de parsing.
