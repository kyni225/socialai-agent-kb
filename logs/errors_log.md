# Journal des erreurs

## Erreurs rencontrées et résolues
- "API key not valid" (Gemini) → clé mal copiée / région non supportée → résolu en basculant sur Groq.
- "429 RESOURCE_EXHAUSTED" (Gemini) → quota gratuit à 0 dans la région → résolu en basculant sur Groq.
- "references non-existing module" → mauvais numéro de module inséré manuellement → résolu en resélectionnant
  la variable via le panneau Make.
- Webhook response renvoyant le JSON brut au lieu des champs séparés → identifié, correction en attente.
