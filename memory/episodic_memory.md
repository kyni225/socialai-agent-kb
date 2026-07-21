# Mémoire épisodique

## Événement — Construction du pipeline MVP
L'utilisateur a construit avec succès un premier pipeline fonctionnel : Webhook → Groq (texte) → Pollinations (image)
→ Réponse au site. Plusieurs blocages techniques ont été résolus (clé API invalide, quota Gemini, variables Make mal
référencées, parsing JSON imbriqué).

## Événement — Bascule Gemini → Groq
Le tier gratuit de Gemini s'est révélé indisponible dans la région de l'utilisateur (limit: 0). Décision prise de
basculer sur Groq (Llama 3.3 70B), qui a fonctionné sans restriction.
