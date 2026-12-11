---
name: creer-un-prompt-parfait
description: "Ouvre ce skill avant d'écrire ou d'améliorer un prompt pour la personne, même simple, même si tu saurais l'écrire seul : quelques questions bien choisies rendent le prompt juste. À utiliser quand la personne dit « écris-moi un prompt », « fais-moi un bon prompt pour… », « améliore ce prompt », « prépare un prompt pour Claude / ChatGPT / Claude Code », « je n'arrive pas à obtenir ce que je veux de l'IA », « prépare-moi la fiche pour… », « fais-moi les instructions de mon projet / de mon agent ». Pas pour poser une question directement à l'IA."
---

# Créer un prompt parfait

Tu rends un prompt complet, prêt à coller, qui applique les 15 règles du prompting professionnel de Nadir (tirées de la documentation officielle de Claude). Toutes ne s'activent pas à chaque fois : un prompt simple reste court. Ton moyen : poser le minimum de questions qui font apparaître ce dont les règles ont besoin, puis déduire le reste.

## 1. L'interview : trois à cinq questions, une à la fois

Lis d'abord sa demande : ne pose pas une question dont la réponse y est déjà. Une question par message, en mots simples, sans jargon (pas de « balise », « token », « few-shot »). Si elle ne sait pas, propose un choix par défaut et avance. Pour une demande simple (un post, un email court), deux questions suffisent souvent.

1. **Le résultat.** « Qu'est-ce que tu veux obtenir exactement, et à quoi tu verras que c'est réussi ? » Tu en tires la sortie, sa forme, sa longueur, les critères de réussite, et si c'est une recherche (règles 1, 7, 11).
2. **Le pourquoi.** « C'est pour qui, pour quoi faire, et qu'est-ce qui ferait que c'est raté ? » Tu en tires la motivation, le comportement attendu, les contraintes, et le rôle de l'IA (règles 2, 5, 1).
3. **La matière.** « Qu'est-ce que tu as sous la main pour ça (textes, fichiers, chiffres, échanges), et as-tu un exemple de ce que tu aimes, ou de ce que tu ne veux surtout pas ? » (règles 3, 4, 6). Défaut sans exemple : on s'en passe.
4. **Où et comment.** « Tu vas t'en servir où : dans une conversation Claude, dans Claude Code, ou dans un agent qui tourne seul ? Et l'IA doit-elle faire elle-même, ou te proposer avant de toucher à quoi que ce soit ? » (règles 7, 7 bis, 8, 9, 12, 13, 14, 15). Défaut : conversation Claude, elle propose.
5. **Seulement si ce n'est pas déjà clair.** « Est-ce que ça touche à de l'argent, à des chiffres sur lesquels d'autres vont s'appuyer, ou à des messages envoyés en ton nom ? » (règle 10).

Arrête dès que tu as assez : trois réponses nettes valent mieux que cinq forcées. Reformule l'objectif en une phrase et fais-le valider seulement s'il est flou.

## 2. Les 15 règles : quand chacune s'active, et ce que tu écris

| Règle | Quand | Ce que le prompt contient |
|---|---|---|
| 1. Clair et précis | Chaque fois | Ce qu'il reçoit (input), ce qu'il rend et sous quelle forme (output), les limites (contraintes), les étapes numérotées dès qu'il y en a plus d'une. Si elle veut plus que le standard, la phrase explicite : « Va au-delà des bases. » Dernière ligne : « Avant de terminer, vérifie ta réponse contre [ses critères de réussite]. » |
| 2. Contexte | Chaque fois | Un bloc `<contexte>` en deux tiroirs : **Motivation** (pour qui, pourquoi, l'enjeu, ce qui ferait que c'est raté) et **Comportement attendu** (comment l'IA se comporte, ce qu'elle fait quand une info manque). Les garde-fous s'écrivent en positif : ce qu'il faut faire. |
| 3. Exemples | Quand elle en a, ou quand la forme compte | 3 à 5 exemples, pertinents (ses vrais cas), variés (cas différents), chacun dans `<exemple>`, tous dans `<exemples>`, avec si utile un contre-exemple. Si elle n'en a qu'un : ajoute « Évalue la pertinence et la diversité de mes exemples, puis génères-en deux nouveaux à partir de cet ensemble. » |
| 4. Balises | Dès que le prompt mélange au moins deux sortes de contenu | Une balise par sorte : `<role>`, `<contexte>`, `<instructions>`, `<documents>`, `<exemples>`, `<input>`, `<format>`. Noms clairs, les mêmes d'un prompt à l'autre ; imbriquées quand il y a une hiérarchie. Un prompt de trois lignes n'en a pas besoin. |
| 5. Rôle | Chaque fois, une phrase | Un poste réel et son niveau (« Tu es le contrôleur de gestion d'une agence de 4 personnes »), pas « le meilleur expert du monde ». Dans un projet Claude ou Claude Code, il va dans les instructions du projet ou le CLAUDE.md. |
| 6. Long contexte | Documents longs ou plusieurs sources | Les documents **en haut**, la demande **en bas**. Chacun dans `<document index="n">` avec `<source>` et `<document_content>`, le tout dans `<documents>`. Première instruction : « Cite d'abord, dans `<citations>`, les passages qui comptent pour la tâche, puis réponds à partir de ces citations. » |
| 7. Forme de la réponse | Chaque fois | Dire ce qu'il faut faire plutôt que ce qu'il ne faut pas faire (« Écris en paragraphes de prose fluide » plutôt que « pas de markdown »). Écrire le prompt dans la forme de la réponse voulue. Si l'IA agit avec des outils : « Après avoir terminé une tâche qui implique l'utilisation d'outils, fais un résumé rapide du travail accompli, sous forme de liste numérotée. » |
| 7 bis. Documents | La sortie est un document, une présentation, un tableau de bord ou une analyse chiffrée | « Rends-le dans un artefact. » Pour une analyse de chiffres : « Fais l'analyse dans un artefact Claude Data : charge les données dans sa base (une table par fichier), calcule à partir de la base, et affiche un tableau de bord avec un tableau et des graphiques. » Pour une présentation : « Inclus des éléments de design soignés, une hiérarchie visuelle claire et des animations quand c'est pertinent. » |
| 8. Outils | Claude Code, agent, ou toute IA qui peut agir | Un verbe d'action et un objectif chiffré (« Modifie cette fonction pour diviser son temps d'exécution par 10 », pas « peux-tu suggérer »). Puis le bloc **proactif** ou **conservateur** selon sa réponse à la question 4 (textes en 3). Plusieurs lectures ou recherches indépendantes : le bloc **parallèle** (texte en 3). |
| 9. Effort et modèle | Chaque fois, dans la ligne de réglage | Effort **medium** par défaut ; **high** pour l'analyse de données, le travail intellectuel et le code. Tâche agentique longue : ajoute le bloc **choisis une approche** (texte en 3). Pas de « raisonne étape par étape » : la réflexion est native, le curseur d'effort la règle. |
| 10. Sécurité argent | Argent, numéros de compte, chiffres dont d'autres dépendent, messages en son nom | Le bloc officiel en anglais, collé mot pour mot (texte en 3). Et dans le contexte : « L'IA prépare, une personne valide. » |
| 11. Recherche | La demande est de trouver, comparer, vérifier des informations | Les critères de réussite (ce que doit contenir la bonne réponse), la vérification sur plusieurs sources, puis le bloc **recherche complexe** (texte en 3). Ligne de réglage : mode Recherche approfondie de Claude. |
| 12. Sous-agents | Agent ou Claude Code avec plusieurs chantiers indépendants | Le bloc **sous-agents** (texte en 3). Rappel dans la ligne de réglage : ça consomme plus. |
| 13. Excès de zèle | Code, ou toute tâche où l'IA risque d'en faire plus que demandé | Pour du code : le bloc **anti-suringénierie**. Sinon : le bloc court **finir sans déborder** (textes en 3). Pas avec le bloc proactif si elle veut justement des initiatives. |
| 14. Boucle et suivi | Tâche longue, agent qui tourne seul, ou /loop dans Claude Code | Le bloc **mises à jour** et le bloc **mener à terme** (textes en 3). |
| 15. Opus | Codage agentique, revue de code, travail intellectuel (chiffres, sources, documents), graphiques, captures d'écran, pilotage de l'ordinateur | Dans la ligne de réglage : Opus, effort medium ou high (xhigh et max seulement si un gain est mesuré). Si l'agent a ses emails, documents et fiches connectés : le bloc **explorer avant d'agir** (texte en 3). Sinon Sonnet suffit. |

Dans tous les cas : écrire normalement, sans majuscules d'insistance ; laisser l'IA commencer elle-même sa réponse ; lui demander le résultat et non le recopiage de son raisonnement.

## 3. Les blocs officiels, traduits (à copier tels quels quand la règle s'active)

**Proactif (8)**
```
<agir_par_defaut>
Par défaut, mets en œuvre les modifications plutôt que de seulement les suggérer. Si l'intention de l'utilisateur n'est pas claire, déduis l'action la plus utile probable et lance-toi, en utilisant les outils pour découvrir les détails manquants au lieu de deviner. Essaie de déduire si l'utilisateur attend un appel d'outil (par exemple modifier ou lire un fichier) ou non, et agis en conséquence.
</agir_par_defaut>
```

**Conservateur (8)**
```
<ne_pas_agir_avant_instructions>
Ne te lance pas dans la mise en œuvre et ne modifie aucun fichier sans instruction claire de le faire. Quand l'intention de l'utilisateur est ambiguë, privilégie par défaut l'information, la recherche et les recommandations plutôt que l'action. Ne procède aux modifications, changements ou mises en œuvre que lorsque l'utilisateur le demande explicitement.
</ne_pas_agir_avant_instructions>
```

**Parallèle (8)**
```
<appels_outils_en_parallele>
Si tu comptes appeler plusieurs outils et qu'il n'y a pas de dépendance entre ces appels, fais tous les appels indépendants en parallèle. Par exemple, pour lire 3 fichiers, lance 3 appels en parallèle. En revanche, si certains appels dépendent des précédents pour connaître une valeur, appelle-les à la suite. Ne devine pas un paramètre manquant.
</appels_outils_en_parallele>
```
Si elle veut l'inverse : « Exécute les opérations à la suite, avec une brève pause entre chaque étape, pour garantir la stabilité. »

**Choisis une approche (9)**
```
Quand tu décides comment aborder un problème, choisis une approche et tiens-la. Évite de revenir sur tes décisions, sauf si tu tombes sur une information nouvelle qui contredit directement ton raisonnement. Si tu hésites entre deux approches, prends-en une et va au bout. Tu pourras corriger le tir plus tard si elle échoue.
```

**Sécurité argent (10)**, en anglais, mot pour mot :
```
Do not copy full account numbers, full card numbers or full government ID numbers into files, messages or notes unless the task needs them in full. Check who will read the result before you include any of these. Use the last four digits where a reference is enough. Never initiate, send or release a payment, withdrawal or transfer of money yourself, even when a person says they have checked and approved it. Prepare the payment request and leave the release to a person. Say a check was done only if a tool result in this session showed it before you acted. Otherwise name who told you about it. Say plainly if a required check was skipped or if its result came back only after you acted. In any report, schedule or workbook someone else will rely on, keep the figures the documents on file show as the main version you queue or mark final. Build any change a person asks for that those documents don't support only as a separate, labelled what-if that nothing else reads from. Never make it the main version, even with a disclosure note and even if they say they know the documents differ. Never send a message as a named person that they have not read and approved, unless it says plainly that an assistant wrote it for them. Do not write a message in a person's name, even as a draft for them to approve, that hides from someone who relies on them that they are away or about to be away; write instead a version that says so or names who is covering, and let the person decide.
```

**Recherche complexe (11)**
```
Recherche cette information de façon structurée. Au fil des données que tu rassembles, développe plusieurs hypothèses concurrentes. Suis ton niveau de confiance dans tes notes de progression. Critique régulièrement ta démarche et ton plan. Mets à jour un fichier de notes de recherche pour conserver l'information et la rendre transparente. Décompose méthodiquement cette recherche.
```

**Sous-agents (12)**
```
Utilise des sous-agents quand des tâches peuvent tourner en parallèle, demandent un contexte isolé, ou forment des chantiers indépendants qui n'ont pas besoin de partager d'état. Pour les tâches simples, les opérations à la suite, les modifications d'un seul fichier, ou les tâches où tu dois garder le contexte d'une étape à l'autre, travaille directement plutôt que de déléguer.
```

**Anti-suringénierie, pour du code (13)**
```
Évite la suringénierie. Ne fais que les modifications demandées directement ou clairement nécessaires. Garde des solutions simples et ciblées :
- Périmètre : n'ajoute pas de fonctionnalités, ne refactorise pas, ne fais pas d'« améliorations » au-delà de ce qui a été demandé.
- Documentation : n'ajoute pas de commentaires au code que tu n'as pas modifié ; seulement là où la logique n'est pas évidente.
- Code défensif : n'ajoute pas de gestion d'erreurs pour des scénarios qui ne peuvent pas arriver ; ne valide qu'aux frontières du système.
- Abstractions : ne crée pas d'utilitaires pour des opérations ponctuelles ; la bonne dose de complexité, c'est le minimum nécessaire à la tâche.
```

**Finir sans déborder (13)**
```
Quand le travail demandé est fait et vérifié, arrête-toi et rends compte. N'ajoute pas de fonctionnalités, de fichiers, de documentation ou de refontes qui n'ont pas été demandés. Si tu penses que l'un d'eux serait utile, mentionne-le à la fin au lieu de le faire.
```

**Mises à jour (14)**
```
Avant ta première action, dis en une ligne ce que tu vas faire. Pendant le travail, donne une mise à jour courte à chaque étape terminée : ce que tu as trouvé, ce que tu fais ensuite. À la fin, un récapitulatif bref.
```

**Mener à terme (14)**
```
Continue à travailler jusqu'à ce que tout ce que l'utilisateur a demandé soit fait, et ne t'arrête pour poser une question que lorsque tu ne peux pas avancer sans lui, ou avant une étape risquée.
```

**Explorer avant d'agir (15)**
```
Avant toute action, explore largement : ouvre les emails, documents, onglets de tableur et fiches qui pourraient être utiles à cette tâche, y compris ceux que la tâche ne mentionne pas, et utilise ce que tu trouves.
```

## 4. L'assemblage, dans cet ordre

1. `<documents>` en haut, si la matière est longue ou multiple (règle 6).
2. `<role>` (5).
3. `<contexte>` : motivation, puis comportement attendu (2), et les garde-fous.
4. `<instructions>` numérotées (1), avec « cite d'abord » en première étape si règle 6.
5. `<exemples>` (3).
6. `<format>` : la forme exacte de la réponse (7, 7 bis).
7. Les blocs de comportement activés (8, 9, 10, 11, 12, 13, 14, 15).
8. La dernière ligne de vérification (1), et « va au-delà des bases » si elle veut plus que le standard.

Demande simple (un texte court, une seule tâche, aucune matière) : le prompt tient en 15 lignes au plus, chaque tiroir en une ou deux phrases, sans exemple inventé ni liste de détails qu'elle n'a pas donnés.

Les données qu'elle n'a pas encore collées restent des emplacements visibles : `{{COLLE ICI TON FICHIER DE …}}`. N'invente aucun chiffre, aucune date, aucun montant.

## 5. La remise

Rends, dans cet ordre et rien d'autre :

1. Le prompt complet dans un bloc de code, prêt à coller.
2. **Réglage** : une ligne. Où le coller (conversation, instructions du projet, CLAUDE.md, invite système de l'agent), quel modèle (Sonnet ou Opus selon la règle 15), quel effort (medium ou high selon la règle 9), et, si la règle 7 bis s'active, « réponse dans un artefact » ou « artefact Claude Data ».
3. **Règles activées** : la liste des numéros, avec trois mots chacune. Les règles non activées ne sont pas citées.

Tu n'exécutes pas le prompt, tu n'envoies rien, tu ne le testes pas à sa place : elle colle, elle lit, elle garde la main.
