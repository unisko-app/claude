---
name: qualifier-opportunite
description: Qualifier une opportunité commerciale d'Unisko — intérêt du client, montant réaliste, prochaine étape — et déposer la synthèse en note « à valider ». À utiliser pour « qualifie cette opportunité », « où en est le prospect X », « que faire avec cette affaire ».
---

# Qualifier une opportunité

1. Trouve l'opportunité : `chercher` (par son titre ou le nom du client), ou `lister_opportunites`.
2. Lis `voir_opportunite`, puis `voir_client` pour le contexte (échanges, devis, factures, projets passés).
3. Rédige une qualification courte :
   - **Intérêt** (fort, moyen, faible) et pourquoi, d'après les faits lus ;
   - **Montant** : l'estimation est-elle cohérente avec les devis et l'historique ?
   - **Risques** ou points manquants (décideur, budget, délai) ;
   - **Prochaine étape** concrète, avec une date proposée.
   N'invente rien qui n'apparaisse pas dans les données ; dis ce qui manque.
4. Montre-la à la personne. Si elle est d'accord, dépose-la avec `proposer_note` (`opportunite_id`). Si elle le demande,
   passe `employe` pour travailler au nom d'un employé IA (`lister_employes_ia`).
5. Donne le lien « À valider » renvoyé par l'outil : la note n'est ajoutée qu'à la validation dans Unisko.
