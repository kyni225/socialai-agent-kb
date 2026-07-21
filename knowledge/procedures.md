# Procédures internes

## Procédure de génération de contenu
1. Réception des données utilisateur via webhook (business, objectif, réseau, style, thème).
2. Appel au module texte (LLM) avec prompt structuré.
3. Parsing du JSON retourné (texte, slogan, hashtags, cta).
4. Appel au module image (génération à partir du thème/style/business).
5. Sauvegarde en base avec statut "brouillon".
6. Retour du résultat à l'interface utilisateur.

## Procédure de publication programmée
1. L'utilisateur choisit une date/heure de publication.
2. Le contenu est enregistré avec statut "en attente" et la date cible.
3. Un scénario planifié (toutes les 15 min) vérifie les publications dont la date est atteinte.
4. Publication via l'API du réseau social concerné.
5. Mise à jour du statut à "publié" ou "erreur".
