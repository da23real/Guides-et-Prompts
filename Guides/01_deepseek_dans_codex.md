# Utiliser DeepSeek directement dans Codex

Tutoriel Windows • 5 décembre 2026

## A. Pourquoi ?

Codex est l'environnement de travail ; DeepSeek peut en devenir le moteur de programmation. On conserve l'interface Codex tout en utilisant une API facturée séparément. Vizards et Copilot ne sont pas nécessaires.

## B. Préparation

**B1.** Installer Codex (application de bureau, extension VS Code ou CLI) et le lancer au moins une fois.

**B2.** Créer un compte sur [DeepSeek Platform](https://platform.deepseek.com/), disposer de crédits API et créer une clé API. Ne jamais montrer cette clé dans une vidéo, un dépôt Git ou une capture d'écran.

**B3.** Fermer Codex. Dans PowerShell, sauvegarder son dossier local (la sauvegarde peut contenir des identifiants : la garder privée).

```powershell
$backup = "$env:USERPROFILE\.codex-backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
Copy-Item -LiteralPath "$env:USERPROFILE\.codex" -Destination $backup -Recurse
```

Ces commandes supposent l'emplacement Windows par défaut de Codex.

## C. Installer DeepSeek

**C1.** Ouvrir PowerShell, sans droits administrateur. Le script officiel peut être téléchargé et examiné avant exécution :

```powershell
$script = "$env:TEMP\codex-deepseek-setup-en.ps1"
Invoke-WebRequest 'https://cdn.deepseek.com/api-docs/codex-deepseek-setup-en.ps1' -OutFile $script
notepad $script
```

**C2.** Une fois le script vérifié, le lancer :

```powershell
& $script
```

Si la politique PowerShell bloque son exécution, ne pas désactiver globalement les protections ; consulter la documentation officielle. La commande directe documentée par DeepSeek est également disponible, mais elle exécute immédiatement le contenu téléchargé :

```powershell
irm https://cdn.deepseek.com/api-docs/codex-deepseek-setup-en.ps1 | iex
```

**C3.** Choisir dans le menu :

- `1` : DeepSeek Flash (`deepseek-flash`).
- `2` : DeepSeek V4 Pro (`deepseek-v4-pro`).
- `9` : restauration de la configuration précédente.

Saisir sa clé API lorsque le script la demande. Pour un premier essai, Flash est un choix raisonnable. Vérifier les tarifs actuels avant utilisation.

**C4.** Relancer Codex. Selon la version, le modèle apparaît sous son nom ou sous « Custom ». Faire une demande simple sans modification de fichiers. Dans le CLI, vérifier aussi le modèle indiqué au démarrage.

## D. Revenir à GPT

**D1.** Fermer Codex, relancer le script officiel et choisir `9`. Redémarrer Codex et se reconnecter à ChatGPT si nécessaire.

**D2.** Les historiques GPT et API tierce sont affichés séparément selon le mode de connexion. La restauration doit faire réapparaître les anciennes sessions GPT ; elle ne revient pas en arrière sur les modifications de code effectuées par DeepSeek. Garder la sauvegarde et utiliser Git pour versionner les projets.

## E. Coûts, consignes et précautions

**E1.** L'API DeepSeek est facturée indépendamment de l'abonnement ChatGPT. Le script peut activer Alpha Search, facturé séparément. Pour couper cette recherche, placer `web_search = "disabled"` au niveau racine de `config.toml` (avant les sections TOML) et redémarrer. Une nouvelle installation peut réactiver la recherche.

**E2.** Le script peut stocker la clé API en clair dans `config.toml`. Ne pas partager le dossier `.codex` ni ses sauvegardes. Le code et le contexte transmis au modèle sont envoyés au fournisseur DeepSeek : vérifier les règles de confidentialité du projet.

**E3.** Les fichiers `AGENTS.md` permettent de conserver les consignes générales et celles des projets. Une règle de non-programmation sans demande explicite reste une instruction comportementale, pas un verrou absolu.

**E4.** Si l'on souhaite garder GPT comme interlocuteur et déléguer seulement la programmation à DeepSeek, suivre le second tutoriel plutôt que basculer manuellement à chaque tâche.

## F. Sources officielles

- [Intégration DeepSeek dans Codex](https://api-docs.deepseek.com/quick_start/agent_integrations/codex/)
- [API Responses DeepSeek](https://api-docs.deepseek.com/guides/responses_api/)
- [Tarifs DeepSeek](https://api-docs.deepseek.com/quick_start/pricing/)

Les menus et modèles peuvent évoluer. La bascule a été réalisée avec succès par l'auteur du retour d'expérience ; ce tutoriel ne constitue pas un test indépendant de toutes les versions de Codex.
