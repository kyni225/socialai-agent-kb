# Tâches ayant échoué ou bloquées (pour apprentissage)

- Génération de texte via Gemini : bloquée par un quota gratuit à 0 dans la région de l'utilisateur → remplacé par Groq.
- Insertion de variables `{{1.xxx}}` avec un mauvais ID de module → erreur "references non-existing module" → corrigé
  en resélectionnant les variables via le panneau plutôt qu'en tapant les indices à la main.
- Webhook response utilisant encore le `content` brut de Groq au lieu des champs séparés du module Parse JSON →
  à corriger (mis en pause pour avancer sur la planification).
