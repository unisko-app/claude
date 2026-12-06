---
name: point-du-matin
description: Point du matin sur l'entreprise dans Unisko — ce qui attend une action aujourd'hui (devis à relancer, factures en retard, opportunités à suivre, tâches dues, propositions à valider), classé par urgence. À utiliser quand la personne demande « mon point du matin », « qu'est-ce que j'ai à faire aujourd'hui », « quoi de neuf dans Unisko ».
---

# Point du matin Unisko

1. Appelle `qui_suis_je` pour savoir dans quelle entreprise et avec quel rôle tu travailles.
2. Appelle `a_traiter`. Si le rôle le permet, appelle aussi `lister_propositions` (ce qui attend déjà une validation).
3. Rends un point court, en français, dans cet ordre :
   - **À faire en premier** : factures en retard (jours de retard, relances déjà envoyées), opportunités dont la
     prochaine étape est dépassée ou du jour.
   - **À relancer** : devis envoyés sans réponse ou dont la validité est dépassée.
   - **Mes tâches dues** : en retard d'abord.
   - **À valider dans Unisko** : propositions en attente (et qui les a préparées).
   - **Congés à décider** (dirigeant).
   Une ligne par élément, avec le montant quand il existe et le lien Unisko fourni par l'outil.
4. Termine par 2 ou 3 actions concrètes que tu peux préparer tout de suite (par exemple « Je prépare les 3 relances ? »).
   Ne prépare rien sans l'accord de la personne.

Rien n'est envoyé depuis Claude : ce que tu prépares arrive dans Unisko « à valider ».
