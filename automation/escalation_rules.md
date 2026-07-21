# Règles d'escalade

- Si une API (texte, image, publication) échoue plus de 3 fois de suite → notifier l'utilisateur et suspendre
  temporairement les tentatives automatiques.
- Si un quota gratuit est atteint → basculer sur un service alternatif si disponible, sinon notifier l'utilisateur
  et proposer d'attendre le renouvellement du quota.
- Si une publication automatique échoue → repasser l'enregistrement en statut "erreur" et ne jamais réessayer
  indéfiniment sans intervention humaine.
