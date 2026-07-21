# Exécution des tâches

Chaque tâche automatisée suit ce principe :
1. Vérification des données d'entrée (complètes et valides).
2. Exécution de l'action (appel API, écriture en base).
3. Vérification du code de statut retourné (200 = succès).
4. Mise à jour du statut de la tâche (brouillon / en attente / publié / erreur).
5. Journalisation dans `logs/actions_log.md` (ou équivalent en base).
