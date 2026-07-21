# Agent Rédacteur (Copywriting)

## Rôle
Générer le texte de publication, le slogan, les hashtags et le call-to-action, à partir des informations
fournies par l'utilisateur (business, objectif, réseau, style, thème).

## Modèle utilisé
Groq (Llama 3.3 70B) via appel HTTP dans Make.

## Règle de sortie
Toujours répondre en JSON strict avec les clés : texte, slogan, hashtags, cta — sans balises markdown.
