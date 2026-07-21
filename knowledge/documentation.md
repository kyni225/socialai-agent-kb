# Documentation technique — Vue d'ensemble

## Architecture globale
Site web / App → Webhook Make → Agent Texte (LLM) → Parse JSON → Agent Image → Sauvegarde (Airtable) → Réponse

## Stack utilisée (version gratuite)
- Automatisation : Make.com
- Texte : Groq (Llama 3.3 70B)
- Image : Pollinations.ai
- Stockage : Airtable
- Réseaux sociaux : APIs officielles (Facebook Graph API, Instagram Graph API, LinkedIn API, etc.)

Voir `tools/make_scenarios.md` pour le détail des scénarios existants.
