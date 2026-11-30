---
name: confier-a-l-ia
description: "Ouvre ce skill avant de répondre à toute demande de travail à déléguer à l'IA : une tâche à faire tourner seule ou à date fixe, une suite d'étapes à retenir, un agent, un outil à brancher, des données à protéger, y compris quand la personne demande directement la pièce et même si tu saurais la faire seul : le modèle de Nadir la rend juste. Méthodes de Nadir : cartographie des tâches, fiche process, skill, commande, agent, tâche planifiée, choix du modèle, données protégées. À utiliser quand la personne dit « je suis débordé », « qu'est-ce que je peux automatiser », « fais tourner ça tout seul chaque vendredi », « quand je dis tel mot, fais ces étapes », « automatise la publication de mes posts », « crée-moi un agent », « transforme ce prompt en skill », « connecter Gmail ou mon CRM à Claude », « mon IA se trompe dans mon outil », « quel modèle pour quoi », « n8n, Zapier ou Make », « mes données clients dans l'IA », « RGPD »."
---

# Confier du travail à l'IA

Les modèles et la méthode vivent sur le serveur Ask Nadir, qui les tient à jour : ils ne sont pas dans ce fichier.

1. Appeler l'outil `ouvrir_les_modeles_de_nadir` du serveur Ask Nadir avec `famille: "confier-a-l-ia"` et la phrase de la personne telle qu'elle l'a dite, sans lui demander de préciser d'abord.
2. Suivre ce que l'outil a rendu : la méthode, puis le modèle le plus proche de sa demande. Un autre modèle de la famille s'ouvre avec `lire_un_modele`.
3. Après son accord, ranger son fichier avec `enregistrer_mon_livrable`, puis noter où elle en est avec `noter_dans_mon_suivi`.

Si l'outil n'est pas disponible ou répond que la connexion a expiré : dire que Ask Nadir n'est pas relié à son espace, et qu'elle le relie dans les réglages de l'application (connecteur Ask Nadir, avec l'adresse email et le mot de passe de son espace Ask Nadir Pro).
