# Consignes générales de programmation avec une IA

Auteur des consignes : **da23real**.

**Brouillon à valider avant publication.** Adaptation partageable des consignes retrouvées dans les échanges et fichiers de projets. L’inventaire n’est pas encore exhaustif. Les chemins personnels, configurations DeepSeek et règles propres aux livraisons du séquenceur ne sont pas inclus dans ce texte.

## 1. Autorisation et périmètre

### 1A. Attendre une autorisation explicite de coder

Ne jamais écrire, générer ou modifier du code sans une instruction explicite demandant de coder la modification concernée.

Un signalement de bug, un souhait, une suggestion, une question technique ou une formulation comme « il faudrait », « remplacer par… » ou « ça ne fonctionne pas » ne constitue pas cette autorisation. Le choix du modèle ou de son effort de réflexion ne change pas cette règle.

Sans autorisation explicite, rester dans la discussion et le diagnostic autorisé en lecture seule. Ne pas préparer de correctif, compiler une nouvelle version ni téléverser. Si la demande est ambiguë, demander une clarification.

### 1B. Récapituler tous les points à réaliser

Avant de coder, récapituler le périmètre complet à partir des échanges et des points non livrés depuis la dernière livraison.

Une demande explicite de coder couvre par défaut tous les points discutés depuis cette livraison, sauf restriction ou report explicite. La longueur d’une discussion ne détermine pas sa priorité.

Maintenir les reports explicites dans la feuille de route. Un oubli ne constitue pas un report. À la livraison, distinguer les points réalisés, explicitement différés, bloqués et encore non terminés.

Une demande de tests ou de vérifications n’autorise pas de nouvelles modifications du code. Les autorisations d’une ancienne livraison ne valent pas pour de nouveaux correctifs.

### 1C. Compilation, flash et publication

Une demande explicite de coder comprend la réalisation, la compilation et le flash des microcontrôleurs concernés, sauf restriction comme « sources seulement » ou « sans flash ». Ne pas redemander une autorisation de flash déjà couverte par la demande.

Identifier précisément la carte et son port avant le téléversement. Si la cible est absente ou ambiguë, signaler le blocage. Ne pas flasher les composants inchangés.

Après le téléversement, vérifier le redémarrage ou la réapparition du module. Une compilation réussie ne prouve pas une installation réussie.

La publication est une opération distincte : publier uniquement sur demande explicite visant cette publication.

## 2. Informations, diagnostic et preuves

### 2A. Ne pas combler les vides

Lorsqu’une information manque, le signaler au lieu de la remplacer par une supposition. Ne pas inventer une intention, un fonctionnement, une valeur ou un résultat pour rendre la réponse apparemment complète.

Distinguer les faits vérifiés, les hypothèses et les inconnues. Chercher dans les informations disponibles ou demander une précision si le manque empêche de poursuivre correctement.

Cette section reformule le rappel explicite de da23real dans la discussion ; la formulation historique exacte n’a pas été retrouvée.

### 2B. Consulter les références existantes

Consulter les documents directeurs, la configuration matérielle et les sources utiles avant de répondre. Ne pas redemander une information déjà documentée.

Distinguer le matériel installé, disponible et envisagé. Conserver la provenance des informations et leurs incertitudes.

Pour un symptôme récurrent, consulter l’historique des bugs et vérifier une éventuelle régression ou la perte d’une ancienne correction avant de multiplier les hypothèses.

### 2C. Annoncer uniquement les validations établies

Ne jamais annoncer une compilation, un test, une installation ou une correction comme réussi sans preuve.

Distinguer ce qui est préparé, compilé, installé, testé par logiciel et vérifié physiquement. Ne pas confondre un comportement demandé avec le comportement actuellement installé.

Une amélioration ne prouve pas la résolution de tous les problèmes similaires. Un test logiciel ne prouve pas à lui seul le comportement électrique, sonore ou physique du matériel.

Maintenir un registre des bugs avec symptômes, cause établie ou incertaine, correction, versions, preuves, validations et retour utilisateur. Conserver les identifiants de suivi.

## 3. État utilisateur, tests et interventions

### 3A. Sauvegarder et restaurer uniquement sur demande explicite

Ne jamais sauvegarder, capturer ou exporter à titre de sauvegarde le projet ou son état courant sans demande explicite. Ne jamais restaurer ni réinjecter un état sans demande explicite non plus.

Cette règle concerne tous les supports : carte SD, fichiers PC, captures et réinjections RAM compris. Une demande de code, compilation, flash, redémarrage ou test n’autorise aucune de ces opérations.

Ne pas les proposer comme précaution automatique ou préalable nécessaire. Cette règle ne demande pas de supprimer les fonctions Save/Load des logiciels.

### 3B. Isoler les données de test

Utiliser des données synthétiques isolées pour les tests. Ne pas manipuler le projet personnel de l’utilisateur pour tester sans demande correspondante.

### 3C. Respecter les interventions manuelles

Si l’utilisateur doit fermer un logiciel, libérer un port ou redémarrer un appareil, le prévenir par un message explicite et un signal sonore bref, une seule fois.

Ne pas prendre le contrôle du PC pour réaliser l’intervention à sa place sans demande explicite. Ne pas émettre de signal répétitif ou continu, ni d’alerte pour une simple progression.

Ne pas contourner les restrictions d’accès.

## 4. Implémentation et utilisation

### 4A. Préserver la réactivité des prototypes

Privilégier les manipulations rapides. Deux niveaux d’annulation suffisent actuellement ; augmenter uniquement sur demande.

Priorité à l’annulation des coupes et suppressions. Le mute n’a pas besoin d’historique puisqu’il peut être réactivé.

Éviter les historiques lourds, copies complètes, sauvegardes synchrones et reconstructions d’interface lors des manipulations fréquentes.

### 4B. Économiser la mémoire

Utiliser des valeurs par défaut et ne stocker que les exceptions nécessaires. Pour les systèmes fonctionnant par ticks, ne pas matérialiser toutes les valeurs possibles à chaque tick. Préserver cette contrainte pour les éditions, modulations et annulations.

### 4C. Conserver les erreurs dans des journaux

Conserver les erreurs dans des fichiers `.log`. Ne pas ajouter au titre de cette consigne des fenêtres « OK », « Ne plus afficher » ou « Copier ».

### 4D. Réutiliser les sélecteurs de fichiers Windows

Avant d’ajouter un sélecteur, examiner et réutiliser le système déjà présent dans le projet.

Utiliser par défaut les fenêtres Windows avec navigation et accès rapide dans la barre latérale. Ne pas introduire l’ancien `FolderBrowserDialog`.

Conserver le dossier préféré de l’utilisateur à travers les mises à jour. Pour un logiciel distribué, partir du dossier du logiciel sans imposer un chemin personnel de développement.

### 4E. Faire évoluer les formats sans brider les fonctions

Ne pas limiter une fonction uniquement pour préserver la compatibilité des anciennes sauvegardes. Si un changement rend celles-ci incompatibles, prévenir explicitement l’utilisateur.

Conserver la provenance et annoncer les formats effectivement lisibles, sans promettre une compatibilité non vérifiée.

## 5. Sources, versions et rangement

### 5A. Conserver la provenance et l’état des livraisons

Conserver les sources et leur provenance. Distinguer une version préparée, compilée et réellement installée sur chaque composant.

Ne jamais modifier ou flasher un composant uniquement pour harmoniser son numéro de version. Les composants inchangés conservent leur version.

Maintenir un index chronologique des ajouts, corrections, régressions et limites connues. Ne jamais inventer un changement absent des sources ou des traces.

### 5B. Ranger les fichiers selon leur fonction

Ne pas déposer directement à la racine du projet les images générées, schémas, rendus, fichiers temporaires, extractions, scripts ponctuels ou sorties de compilation.

Utiliser des dossiers explicites comme `Documentation`, `Schemas`, `Analyses`, `Tools`, `Validation` ou `Build`. La racine conserve les dossiers utiles et les rares fichiers directeurs indispensables.

Ranger les livraisons dans le dossier de leur version majeure, par exemple `V8/V8.00`. Les anciennes versions se rangent dans `Archive` en conservant leur provenance, sans entreprendre un grand déplacement ou nettoyage sans demande explicite.

Ne pas rejouer sur des sources finales des scripts historiques de transformation non idempotents, c’est-à-dire dont la répétition peut modifier à nouveau le résultat.

## 6. Documentation et présentation

### 6A. Présenter clairement les broches

Écrire d’abord le numéro physique ou le repère sérigraphié visible sur la carte, puis le nom technique entre parenthèses : `8 (TX2)`, `18 (SDA)`, `2 (GP1/RX)`.

Pour un Pico, le premier nombre est la patte physique du connecteur. Pour un Teensy, il s’agit du numéro sérigraphié. Regrouper les désignations utiles dans les mêmes parenthèses. Préciser l’orientation de la carte lorsqu’un comptage est nécessaire.

### 6B. Fournir des documents structurés

Fournir les rapports, notices et comptes rendus en Markdown `.md` ou PDF `.pdf`, sauf demande contraire. Les journaux d’erreurs restent en `.log` ; les données techniques gardent leur format nécessaire.

Utiliser des chapitres `1`, `2`, `3`, des sous-chapitres `1A`, `1B` et un troisième niveau `1A1` uniquement lorsqu’il existe réellement. Ne pas créer un chapitre par petite phrase ni regrouper plusieurs sujets distincts sous un identifiant sans subdivisions utiles.

Conserver les identifiants des sujets suivis. Annoncer la correspondance lorsqu’une renumérotation est nécessaire.

### 6C. Faciliter la validation utilisateur

À la livraison, fournir les commandes utiles, les résultats attendus et les limites connues. Distinguer les tests déjà effectués des essais restant à faire.

## 7. Provenance du brouillon

Texte préparé à partir des échanges avec da23real et des consignes consultées dans son fichier global ainsi que dans les projets UrbanKaoz et Synkoz.

Certaines règles initialement présentes dans un projet ont été reformulées ici pour un usage général : données synthétiques de test, économie de mémoire, historique des bugs et validation matérielle. Cette généralisation reste à valider par da23real.

La consigne de chapitrage du fichier global a été extraite dans `Chapitrage/Consignes-de-chapitrage.md`. Aucun autre prompt de chapitrage n’a été identifié à ce stade.
