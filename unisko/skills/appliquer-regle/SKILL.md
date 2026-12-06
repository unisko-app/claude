---
name: appliquer-regle
description: Appliquer maintenant une règle d'employé IA d'Unisko (« Quand… alors… »), au nom de son employé, avec l'abonnement Claude de la personne. À utiliser quand la demande vient du bouton « Faire dans Claude » d'Unisko, ou pour « applique la règle X », « fais ce que ferait Léa », « lance la règle des relances ».
---

# Appliquer une règle d'Unisko

1. Si la demande donne l'identifiant de la règle, appelle `voir_regle` avec cet identifiant. Sinon, `lister_regles` et
   retrouve-la par son nom ou son employé IA.
2. Suis `comment_faire` : il dit ce que la règle ferait (action, consigne écrite par l'entreprise, condition « et
   seulement si ») et au nom de quel employé IA travailler.
3. Si la règle a une condition, vérifie-la d'abord avec les outils de lecture ; si elle n'est pas remplie, dis-le et
   arrête-toi.
4. Lis ce qu'il faut (`a_traiter`, `lister_devis`, `voir_projet`…), puis prépare le résultat avec les outils
   `proposer_…`, en passant `employe` = l'employé de la règle. Le travail apparaît dans son historique, sans coût.
5. Résume ce qui a été déposé et donne le lien « À valider ». Rien n'est envoyé ni créé avant la validation dans Unisko.

Si un outil refuse (employé en pause, autorisation manquante, rôle), explique le refus tel quel : ne contourne pas en
signant « Claude » sans l'accord de la personne.
