# GPT chef de projet, DeepSeek programmeur

Tutoriel Windows • 5 décembre 2026

## A. Le principe

L'utilisateur décide quand programmer. GPT reste l'interlocuteur dans Codex : il comprend le projet, discute des solutions et prépare les missions. Une deuxième instance Codex, configurée avec DeepSeek, réalise le code et les tests. GPT reçoit un rapport et reprend seulement si nécessaire.

```mermaid
flowchart TD
  U[Utilisateur] --> G[GPT dans Codex : discussion et conception]
  G --> A{Programmation explicitement autorisée ?}
  A -->|Non| G
  A -->|Oui| D[DeepSeek via codex exec]
  D --> T[Code, tests et rapport]
  T --> R{Résultat vérifié ?}
  R -->|Oui| F[GPT présente le résultat]
  R -->|Non| C[GPT reprend et corrige]
  C --> F
```

Ce montage utilise deux configurations locales, sans Vizards ni serveur MCP obligatoire. La méthode a fonctionné sur l'installation à l'origine de ce tutoriel ; les détails du script effectivement créé sur cette machine ne sont pas disponibles ici. On propose donc de faire construire et tester la passerelle par Codex lui-même.

## B. Préparer deux configurations indépendantes

**B1.** Suivre le tutoriel `01_deepseek_dans_codex.md` et vérifier que DeepSeek fonctionne. Fermer Codex. Dans PowerShell, copier sa configuration avant de restaurer GPT :

```powershell
$source = "$env:USERPROFILE\.codex"
$target = "$env:USERPROFILE\.codex-deepseek"
if (Test-Path $target) { throw 'Le dossier cible existe déjà : ne pas écraser.' }
Copy-Item -LiteralPath $source -Destination $target -Recurse
```

La copie contient potentiellement des identifiants et historiques privés. Ne jamais la publier. Ces commandes supposent les chemins par défaut.

**B2.** Relancer le script officiel DeepSeek, choisir `9` et redémarrer Codex pour retrouver GPT via son abonnement ChatGPT.

```powershell
irm https://cdn.deepseek.com/api-docs/codex-deepseek-setup-en.ps1 | iex
```

Cette commande exécute du code distant : examiner le script au préalable, comme expliqué dans le premier tutoriel.

**B3.** Vérifier que `.codex-deepseek/config.toml` pointe bien vers DeepSeek et que son éventuel `model_catalog_json` pointe vers le catalogue copié dans `.codex-deepseek`, et non vers `.codex/models.json`. Utiliser un chemin absolu valide pour sa machine (les slashs `/` évitent les problèmes d'échappement TOML). Vérifier de même les chemins absolus spécifiques au fournisseur. Ne pas afficher la clé API.

## C. Tester le deuxième moteur

**C1.** Dans une nouvelle fenêtre PowerShell :

```powershell
codex --version
```

Si la commande est absente, installer le CLI en suivant la [documentation Codex](https://developers.openai.com/codex/cli/). Une installation avec npm est possible si Node.js est installé : `npm install -g @openai/codex`.

**C2.** Tester DeepSeek dans un dossier de test, en lecture seule :

```powershell
$env:CODEX_HOME = "$env:USERPROFILE\.codex-deepseek"
$test = Join-Path $env:TEMP 'codex-delegation-test'
New-Item -ItemType Directory -Force -Path $test | Out-Null
Set-Location $test
codex -a never exec --skip-git-repo-check --sandbox read-only "Dis bonjour sans modifier aucun fichier."
```

Vérifier le fournisseur et le modèle dans les informations de lancement, pas seulement en demandant à l'IA son nom. Fermer cette fenêtre PowerShell après le test : `CODEX_HOME` ne doit pas être défini globalement pour tout Windows. Vérifier que l'application graphique utilise toujours GPT.

## D. Faire construire la passerelle par GPT

**D1.** Ouvrir Codex GPT et lui coller le prompt suivant. C'est l'autorisation explicite de créer les outils d'intégration, pas de modifier les projets existants.

> Je souhaite utiliser GPT dans Codex comme chef de projet et DeepSeek comme programmeur. GPT utilise mon abonnement ChatGPT et le dossier `.codex`. DeepSeek dispose de sa configuration indépendante `.codex-deepseek`.
>
> Je t'autorise à créer et tester les outils nécessaires à cette intégration, sans modifier mes projets existants.
>
> Vérifie les chemins, la version de Codex CLI, le catalogue de modèles, l'authentification et les permissions réelles. Ne révèle aucune clé API. Préserve mes historiques, configurations et instructions.
>
> Crée une passerelle locale réutilisable depuis tous mes projets, en utilisant `codex exec` et `CODEX_HOME` limité au processus enfant. Transmets le dossier de travail exact, les contraintes du projet, la mission et les critères de réussite. L'outil doit transmettre les arguments sans interpréter le texte utilisateur comme une commande shell.
>
> GPT est mon unique interlocuteur. Il peut lire et discuter du code, mais ne doit ni programmer ni déléguer une programmation sans demande explicite de ma part. Une suggestion, un signalement de bug ou une approbation de solution ne constitue pas une autorisation de coder.
>
> Lorsque j'autorise la programmation, délègue systématiquement à DeepSeek. Il modifie les fichiers nécessaires, compile et teste dans le périmètre autorisé. Limite à trois cycles de correction après la première implémentation, avec une limite de temps raisonnable. Mets fin à l'exécution si elle tourne en rond.
>
> DeepSeek doit fournir un rapport structuré : statut (réussite, partiel ou échec), fichiers modifiés, résumé des changements, commandes et résultats réels des tests, erreurs restantes, tentatives effectuées, recommandations de reprise. Un test non exécuté ne doit jamais être annoncé comme réussi.
>
> GPT vérifie le rapport et les modifications de façon ciblée. En cas d'échec confirmé, GPT reprend automatiquement dans les limites de l'autorisation initiale. En cas d'action hors périmètre, demander une nouvelle autorisation. Ne jamais lancer deux agents en écriture simultanée sur les mêmes fichiers.
>
> Empêche toute délégation récursive : le profil DeepSeek ne doit pas contenir les instructions de délégation de GPT et doit ignorer les éventuelles consignes de délégation présentes dans les projets. Ne lui expose pas l'outil de délégation si possible.
>
> Ajoute les règles au fichier global `AGENTS.md` de GPT sans écraser les consignes existantes. Vérifie les instructions globales copiées dans le profil DeepSeek afin qu'elles soient adaptées au rôle de programmeur. Ne supprime pas les règles métier ou de sécurité.
>
> Conserve la sandbox. Configure les permissions minimales nécessaires, sans accès illimité au système. Teste le tout dans un dossier indépendant, y compris le cas où je discute sans autoriser de programmation, le cas de réussite et le cas d'échec. Fournis-moi un récapitulatif des fichiers créés et de la procédure de désinstallation.

**D2.** La passerelle peut utiliser une invocation équivalente à celle-ci (exemple technique, pas un script complet) :

```powershell
# Dans le processus enfant uniquement, avec le dossier du projet comme répertoire de travail
$env:CODEX_HOME = "$env:USERPROFILE\.codex-deepseek"
codex -a never exec --sandbox workspace-write --json -o rapport.txt "Mission explicitement autorisée et critères de test"
```

Le wrapper doit gérer le chemin de sortie, le code de retour, les délais, les erreurs, le réseau nécessaire et la récupération du rapport. Ne pas considérer le code de retour seul comme une preuve de réussite. Vérifier les options avec `codex exec --help` sur la version installée.

## E. Éviter les demandes sandbox incessantes

**E1.** Sur l'installation d'origine, la délégation a provoqué des demandes de validation très fréquentes. Il faut identifier si elles viennent du Codex principal ou du processus enfant.

**E2.** Prompt de dépannage à coller dans GPT :

> Identifie quelles commandes et quel agent provoquent les validations répétées. Pour le processus DeepSeek, utilise si possible `workspace-write` et `approval_policy = "never"`, afin que les opérations autorisées s'enchaînent et que les autres restent bloquées. Pour GPT, recherche une autorisation persistante strictement limitée à notre passerelle et à ses arguments nécessaires. Ne désactive pas la sandbox ni les protections générales. Vérifie l'accès réseau requis et les permissions de compilation, sans élargir inutilement les droits. Préserve ma règle de non-programmation sans autorisation explicite.

**E3.** Paramètres du profil enfant, si nécessaires, au niveau racine du fichier TOML :

```toml
sandbox_mode = "workspace-write"
approval_policy = "never"
```

`never` ne signifie pas que tout est autorisé : les opérations interdites échouent sans demande d'approbation. La sandbox extérieure de GPT peut encore bloquer le lancement, les accès au profil ou le réseau. Ne pas contourner ces protections ; configurer les permissions prises en charge ou conserver une validation ciblée. Les règles `AGENTS.md` ne constituent pas une barrière technique absolue.

## F. Utilisation quotidienne

**F1.** « On pourrait ajouter cette fonctionnalité ? » → GPT discute, aucun changement de fichier.

**F2.** « Oui, cette solution me paraît bien. » → GPT attend toujours l'autorisation de programmer.

**F3.** « Maintenant tu peux programmer. » → GPT prépare la mission, DeepSeek code et teste, GPT reçoit le rapport.

**F4.** En cas de réussite, GPT vérifie les modifications essentielles ; en cas d'échec, il reprend la tâche autorisée. Demander un résumé indiquant qui a réellement codé, quels tests ont été exécutés et si GPT a dû reprendre.

## G. Limites et sécurité

**G1.** Les deux agents doivent travailler séquentiellement ; utiliser Git et sauvegarder le travail avant une intervention. Ne jamais effacer les modifications préexistantes de l'utilisateur.

**G2.** GPT consomme encore du quota pour orchestrer et vérifier ; DeepSeek consomme des crédits API pour coder. Une économie de quota n'est pas garantie ni quantifiée. Éviter la relecture systématique de tout le dépôt.

**G3.** Le contexte et le code confiés à DeepSeek sont transmis à son API. Vérifier les droits et la confidentialité. Protéger les clés, limiter les journaux et ne pas publier les profils locaux.

**G4.** Pour arrêter la délégation, demander à GPT de désactiver ses règles de délégation et de retirer uniquement les outils créés à cet effet. Conserver les sauvegardes et historiques. Le profil `.codex` de GPT reste indépendant.

## H. Documentation

- [DeepSeek : intégration Codex](https://api-docs.deepseek.com/quick_start/agent_integrations/codex/)
- [Codex CLI](https://developers.openai.com/codex/cli/)
- [Codex : workflows avec plusieurs agents](https://developers.openai.com/cookbook/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk)
- [Codex comme plateforme : exec et autres intégrations](https://developers.openai.com/blog/codex-as-a-platform)

Ce tutoriel décrit une orchestration personnalisée, non une fonction native prête à activer. La passerelle et son comportement doivent être testés sur chaque installation.
