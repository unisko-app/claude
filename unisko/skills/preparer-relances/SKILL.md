---
name: preparer-relances
description: Préparer les relances des devis envoyés restés sans réponse dans Unisko, à valider avant tout envoi. À utiliser pour « relance mes devis », « prépare les relances », « quels devis relancer ».
---

# Préparer les relances de devis

1. `lister_devis` avec `sans_reponse: true` : devis envoyés sans réponse ni relance depuis 14 jours, ou dont la
   validité est dépassée.
2. S'il n'y en a pas, dis-le simplement. Sinon, présente la liste (client, devis, envoyé le, dernière relance) et demande
   lesquels relancer.
3. Pour chaque devis retenu, lis `voir_devis` puis rédige un e-mail court (5 à 8 lignes) :
   - courtois, sans pression ; rappelle le devis (titre, numéro, date d'envoi) ;
   - propose d'en parler ou de l'ajuster ; aucun prix, délai ni promesse absents du devis ;
   - formule « Bonjour Madame/Monsieur Nom » si le contact est connu ; termine par « Bien cordialement, ».
4. Montre les textes. Après accord, appelle `proposer_relance_devis` pour chacun (`objet`, `message`, et `employe` si la
   personne veut que ce soit au nom d'un employé IA).
5. Rappelle que rien n'est parti : la relance validée attend dans Unisko, dans « Relances validées, à envoyer », où la
   personne la relit et l'envoie.
