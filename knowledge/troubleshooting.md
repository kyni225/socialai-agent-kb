# Dépannage

## Erreur "API key not valid" (Gemini/Groq)
- Vérifier que la clé est correctement copiée, sans espace, sans guillemets.
- Vérifier que la clé n'a pas été régénérée/supprimée entre-temps.

## Erreur 429 "quota exceeded"
- Le service gratuit a atteint sa limite. Vérifier la disponibilité régionale (ex: Gemini bloqué dans certaines régions).
- Basculer sur un service alternatif (Groq à la place de Gemini).

## Le JSON renvoyé par le LLM contient des balises ```json
- Renforcer le prompt : "Ne mets aucun texte avant ou après le JSON, pas de balises markdown."
- En sécurité, nettoyer avec une fonction `replace()` dans Make.

## Le module "Parse JSON" ne remonte pas les bons champs
- Vérifier que le champ "JSON string" pointe bien sur `content` (pas sur le message entier avec `role`).
