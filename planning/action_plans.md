# Plans d'action détaillés

## Plan d'action — Planification des publications
1. Créer la table Airtable `Publications` (voir `knowledge/procedures.md`).
2. Ajouter le module Airtable "Create a record" dans le scénario existant.
3. Modifier le formulaire du site pour inclure une date/heure de publication.
4. Créer un second scénario Make déclenché toutes les 15 minutes ("Schedule").
5. Ce scénario filtre les enregistrements Airtable avec statut "en attente" et date atteinte.
6. Publier via l'API du réseau concerné, puis mettre à jour le statut.

## Plan d'action — Base de connaissances de l'agent
1. Générer tous les fichiers identity/knowledge/user/memory/working_memory/agents/planning/automation/tools/logs.
2. Les regrouper dans une archive téléchargeable.
3. Les importer dans la base vectorielle (RAG) choisie (ex: un module Make + un store vectoriel, ou un outil comme
   un simple stockage de texte indexé selon la solution retenue par l'utilisateur).
