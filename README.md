# Plug-in Unisko pour Claude

Le connecteur Unisko (serveur MCP `https://crm.unisko.app/api/mcp`, connexion OAuth) et cinq compétences :
point du matin, qualification d'opportunité, relances de devis, comptes rendus, application d'une règle d'employé IA.

Installation (Claude Code ou Cowork), une fois ce dossier publié dans un dépôt public :

```
/plugin marketplace add lassenceloic/unisko-claude
/plugin install unisko@unisko
```

Sur claude.ai et Claude Desktop, le connecteur s'ajoute seul (Paramètres › Connecteurs) ; la page « Connecter Claude »
d'Unisko donne le lien d'ajout direct.

Rien n'est envoyé ni facturé depuis Claude : ce que Claude prépare arrive dans Unisko « à valider ».
