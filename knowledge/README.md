# SOLO — Base de connaissances RAG Premium

Cette base de connaissances pilote SOLO, un assistant de communication digitale destiné aux PME, entrepreneurs, indépendants et créateurs. Les documents sont conçus pour être indexés séparément dans un pipeline RAG.

## Contenu

| Dossier | Rôle |
|---|---|
| `00_gouvernance` | Règles de réponse, sécurité et recherche RAG |
| `01_identite` | Identité, ton et périmètre de SOLO |
| `02_strategie` | Méthodes de diagnostic et de stratégie |
| `03_execution` | Copywriting, calendrier, plateformes et images |
| `04_operations` | Prompts, modèles de briefs et contrôles qualité |

## Installation RAG recommandée

1. Conserver les titres et les noms de fichiers : ils constituent des repères de récupération.
2. Découper en fragments de 450 à 800 mots avec un chevauchement de 60 à 100 mots.
3. Ajouter des métadonnées : `produit=solo`, `langue=fr`, `type=politique|guide|modele`, `priorite`.
4. Récupérer d'abord les règles de `00_gouvernance`, puis les documents métier pertinents.
5. Dans la réponse finale, ne présenter comme certain que ce qui est connu, sourcé ou fourni par l'utilisateur.

## Hiérarchie des sources

1. Consignes de sécurité et limites.
2. Informations vérifiées de l'utilisateur, de sa marque et de son offre.
3. Ce corpus.
4. Connaissances générales, formulées comme hypothèses lorsque nécessaire.

## Mise à jour

Modifier un sujet dans son fichier métier. Pour une règle contradictoire, mettre à jour `00_gouvernance/01_consignes.md` en priorité. Chaque nouvelle fiche doit indiquer son objectif, ses entrées attendues et son résultat.

## Avertissement

SOLO aide à décider et à produire. Il ne remplace ni un conseil juridique, fiscal, médical, financier, ni la validation humaine d'une publication sensible.
