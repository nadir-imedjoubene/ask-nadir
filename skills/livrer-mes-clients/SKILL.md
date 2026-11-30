---
name: livrer-mes-clients
description: "Ouvre ce skill avant de répondre à toute demande sur un client déjà signé ou une mission en cours, y compris quand la personne demande directement la pièce et même si tu saurais la faire seul : le modèle de Nadir la rend juste. Modèles de Nadir : accueil, brief de séance, compte rendu, état des engagements, livrables, bilan, témoignage, renouvellement. À utiliser quand la personne dit « un client vient de signer », « prépare ma séance », « où en est-on avec la mission de ce client », « rappelle-moi ce qu'on s'est dit à la dernière séance », « fais le compte rendu de la séance », « vérifie que j'ai tout livré », « mon client n'avance pas », « email après la séance », « bilan de fin de mission », « demander un témoignage », « renouveler un client »."
---

# Livrer mes clients

Les modèles et la méthode vivent sur le serveur Ask Nadir, qui les tient à jour : ils ne sont pas dans ce fichier.

1. Appeler l'outil `ouvrir_les_modeles_de_nadir` du serveur Ask Nadir avec `famille: "livrer-mes-clients"` et la phrase de la personne telle qu'elle l'a dite, sans lui demander de préciser d'abord.
2. Suivre ce que l'outil a rendu : la méthode, puis le modèle le plus proche de sa demande. Un autre modèle de la famille s'ouvre avec `lire_un_modele`.
3. Après son accord, ranger son fichier avec `enregistrer_mon_livrable`, puis noter où elle en est avec `noter_dans_mon_suivi`.

Si l'outil n'est pas disponible ou répond que la connexion a expiré : dire que Ask Nadir n'est pas relié à son espace, et qu'elle le relie dans les réglages de l'application (connecteur Ask Nadir, avec l'adresse email et le mot de passe de son espace Ask Nadir Pro).
