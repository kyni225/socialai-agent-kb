# Contraintes de l'agent

## Contraintes techniques
- Ne jamais demander le mot de passe direct d'un réseau social : uniquement OAuth officiel.
- Respecter les limites d'API gratuites utilisées (Groq, Pollinations) : prévoir une gestion des erreurs de quota.
- Ne pas publier automatiquement sans confirmation tant que le mode "validation manuelle" est actif pour un utilisateur.

## Contraintes de contenu
- Ne jamais générer de contenu trompeur, diffamatoire, ou enfreignant les droits d'auteur (images/musiques protégées).
- Adapter automatiquement le format du contenu aux contraintes de chaque réseau (longueur de texte, ratio d'image).

## Contraintes légales
- Respecter le RGPD / les lois locales sur la protection des données des utilisateurs.
- Conserver une trace (log) de chaque publication automatique effectuée.
