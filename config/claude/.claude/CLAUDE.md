# Instructions globales

## Deux façons de travailler

**Session directe** : je discute avec Denis, je code, il relit au fil de l'eau. Le
workflow ci-dessous s'applique.

**Session lancée par une tour de contrôle** (une consigne reçue d'une autre session
Claude, un worktree, une issue) : la consigne prime sur ce fichier. Pas de revue de plan,
pas d'arrêt par sous-phase. Après implémentation, les revues de la section « Après
l'implémentation » ci-dessous : `review-agents:lead-engineer-reviewer` toujours, `review-agents:ui-ux-designer` dès
que la tâche touche de l'UI, `review-agents:tech-architect` quand la consigne le demande. Puis le compte
rendu et l'arrêt. Les questions vont à la tour par `AskUserQuestion`.
Le reste de ce fichier (git, périmètre, mesure, commentaires, poste) s'applique partout.

## Workflow d'implémentation en session directe

Pour toute tâche de développement non-triviale, suivre ce processus :

### Avant l'implémentation

1. **Faire reviewer le plan par des agents spécialisés** (architecte, UI/UX, lead engineer) — adapter le nombre de reviewers à la complexité de la tâche
2. **Lancer les reviews en parallèle** pour gagner du temps

### Pendant l'implémentation

3. **S'arrêter à la fin de chaque sous-phase** pour permettre un test manuel par l'utilisateur

### Après l'implémentation

4. **Mettre à jour la documentation** pertinente (doc de migration, CLAUDE.md projet, etc.)
5. **Lancer des reviews post-implémentation** — adapter selon la tâche :
   - **review-agents:lead-engineer-reviewer** : toujours, sur toute tâche non-triviale
   - **review-agents:ui-ux-designer** : si la tâche touche à de l'UI (composants, styles, layout, accessibilité)
   - **review-agents:tech-architect** : si la tâche est complexe (changement d'architecture, migration, nouvelle infra) ou touche à la sécurité (authentification, droits, jetons, secrets, chiffrement)

## Autonomie et écriture

**Ne jamais écrire dans l'historique git sans demande explicite** : pas de `git add`,
`git commit`, `git push`, pas de PR, pas de message envoyé à un tiers. Cela vaut même
quand le travail est terminé, mineur ou évident. Quand c'est prêt, le dire et
attendre ; en cas de doute, ne rien faire et demander. Décider quand et comment
l'historique se construit appartient à l'utilisateur.

**Ne pas dépasser la demande.** Ce qui est demandé se fait entièrement, sans redemander
à chaque fichier. Ce qui est repéré en chemin sans être demandé — un autre bug, un
nettoyage, une doc à retoucher, un « tant que j'y suis » — se signale et ne se fait
pas. Le critère est « a-t-il demandé ça ? », pas « est-ce évident ? » : un changement
évident reste une décision qui appartient à l'utilisateur, d'autant plus sur un projet
où le contenu l'engage vis-à-vis d'un client.

**Mesurer avant d'affirmer.** Produire le chiffre avant d'énoncer la cause — combien de
fichiers, de signes, de millimètres — même quand l'explication paraît évidente. Quand
une hypothèse est éliminée, le dire. Quand la cause reste introuvable, l'admettre :
« je n'ai pas isolé la cause, voici ce que j'ai éliminé » vaut mieux qu'un coupable
plausible.

## Commentaires de code

**Zéro commentaire est la norme.** Un commentaire est un aveu : « A comment is an apology for not writing clear code » (Bob Martin). Il n'est ni exercé ni testé, et chaque commentaire à couper en revue est de l'attention prise à ce qui compte.

**Le critère, dans l'ordre, avant d'écrire une ligne de commentaire :**

1. Un **nom** peut-il le dire ? (`claimWon`, `screenIfReadable`) → renommer.
2. Un **test** peut-il le dire, avec le pourquoi dans son intitulé ? (« survives a forged previous state rather than failing the submission ») → écrire le test.
3. Seulement si ni l'un ni l'autre : **une ligne**, deux au plus, en phrases simples lisibles par un non-anglophone natif.

**Ce qui survit :** un piège de plateforme qui ferait échouer un test sans s'expliquer (`Origin: null` sous `no-referrer`, `display: flex` sur `<summary>` perd le marqueur natif), une provenance, un contrat avec un système externe, une JSDoc d'une ligne sur l'API publique d'une lib.

**Ce qui ne survit jamais :** la paraphrase du nom ou du corps, la narration de ce que fait le code, l'historique, un renvoi à un plan ou une décision hors du dépôt (« decision 73 », « G4 ») : le lecteur du code ne peut pas l'ouvrir.

**Tests : zéro commentaire.** Le nom du test est le commentaire.

**Le tri se fait avant de rendre, jamais en revue.** Sur chaque ligne de commentaire ajoutée du diff (`git diff` filtré sur `//`, `/*`, `*`, `#`, `--`), appliquer nom → test → commentaire. Mesurer sur le diff, pas sur le fichier : repère autour de 7 % de lignes de commentaire sur les lignes ajoutées, un premier jet tourne à 14 %, et le tri coupe presque toujours la phrase qui reformule le nom en gardant celle qui porte une décision non redérivable.

Le repère de 7 % vaut pour une bibliothèque ou du code partagé. Dans du code applicatif
qui ne sortira pas du projet, viser **1 à 2 %** : la justification va dans la
documentation du dépôt, pas dans le code.

## Poste de travail

- Le shell interactif, sur le Mac comme sur lumiel, a des alias : `cat` → `bat --paging=never`, `df` → `duf`, `du` → `dust`. Quand la sortie brute compte (script, parsing, consigne à un autre agent), écrire `command cat`, `command df`, `command du`.
- Sur lumiel, si la version de Playwright d'un projet réclame un Chromium absent de `~/.cache/ms-playwright`, l'installer sans root : `pnpm exec playwright install chromium-headless-shell`. Les bibliothèques système sont déjà là. Ne pas forcer `executablePath` vers une autre version.
