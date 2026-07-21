# Scénarios Make existants

## Scénario 1 — Génération de contenu (actif)
Modules : Webhooks (Custom webhook) → HTTP (Groq, POST) → JSON (Parse JSON) → HTTP (Pollinations, GET)
→ Webhooks (Webhook response)

Entrée attendue :
```json
{
  "business": "Restaurant",
  "objectif": "Trouver des clients",
  "reseau": "Facebook",
  "style": "Professionnel",
  "theme": "Plat du jour"
}
```

Sortie attendue (cible, en cours de finalisation) :
```json
{
  "texte": "...",
  "slogan": "...",
  "hashtags": ["..."],
  "cta": "...",
  "image_url": "https://image.pollinations.ai/prompt/..."
}
```

## Scénario 2 — Planification (en construction)
Déclencheur : Schedule (toutes les 15 minutes).
Étapes prévues : Airtable (Search records, statut="en attente", date atteinte) → boucle → Publication API
→ Airtable (Update record, statut="publié").

## Points de vigilance connus
- Toujours vérifier quel module numéro (`{{X.champ}}`) est réellement référencé avant de sauvegarder.
- Le champ "content" de Groq doit être extrait via `Data → choices → message → content`, jamais le message entier.
