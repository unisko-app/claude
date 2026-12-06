---
name: compte-rendu
description: Rédiger un compte rendu (réunion, point de projet, synthèse de semaine) et le ranger dans Unisko, à valider ; en tirer les tâches. À utiliser pour « fais le compte rendu », « résume la réunion dans Unisko », « note ce qu'on a décidé sur le projet X ».
---

# Compte rendu dans Unisko

1. Rassemble la matière : les notes ou le texte donnés par la personne, et si un projet est concerné, `voir_projet`
   (tâches, échéances, équipe).
2. Rédige le compte rendu :
   - **Titre** court avec la date (« Point chantier du 5 décembre ») ;
   - **Décisions** ;
   - **Actions** : qui, quoi, pour quand ;
   - **Points ouverts**.
   Style sobre, phrases courtes, aucun fait inventé.
3. Après accord, `proposer_compte_rendu` (`titre`, `texte`, `projet_id` si un projet est concerné).
4. Propose ensuite de créer les actions comme tâches du projet : `proposer_tache` pour chacune (titre, échéance,
   priorité), créées seulement quand la personne les valide dans Unisko.
