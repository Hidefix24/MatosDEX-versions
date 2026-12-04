# MatosDEX — téléchargements

MatosDEX est une application Windows d'entraînement à la reconnaissance de matériel à partir de photos. Elle existe en **deux versions**. Téléchargez-les dans [Releases](../../releases/latest).

## Quelle version choisir ?

| | **Autonome** | **Installateur** |
|---|---|---|
| Fichier | `MatosDEX-autonome.exe` (environ 1,7 Go) | `MatosDEX_…_x64-setup.exe` (environ 6 Mo) |
| Base de photos | **Incluse**, prête à l'emploi | Non incluse (voir plus bas) |
| Comparaison d'images | Incluse | Non incluse |
| Installation | Aucune : on double-clique | Assistant d'installation, **sans droits administrateur** |
| Où il écrit sur l'ordinateur | Dans votre dossier utilisateur, lors du premier lancement (cela peut prendre plusieurs minutes) | Uniquement dans son dossier d'installation (dossier `donnees` à côté du programme) |
| Pour qui | Votre **ordinateur personnel** | Un ordinateur **protégé par un antivirus** ou géré par quelqu'un d'autre |

**En résumé**
- Vous voulez tout avoir tout de suite sur votre PC : prenez **Autonome**.
- Vous êtes sur un poste surveillé (travail, école, antivirus strict) ou sans accès Internet : prenez **Installateur**. Il ne crée pas de dossiers cachés ailleurs et n'extrait aucune grosse archive au premier lancement, ce qui évite de déclencher certains antivirus. Aucun antivirus n'est garanti : les programmes ne sont pas signés par un éditeur reconnu.

## Avec l'installateur : ajouter la base de photos

L'installateur ne contient aucune photo. Pour en ajouter, utilisez les boutons d'import et d'export de l'application pour partager les images et fiches : importez la base exportée depuis une autre installation, ou placez un dossier `Images` à côté du programme. La comparaison d'images demande en plus les fichiers SigLIP et ONNX Runtime dans un dossier `siglip` à côté du programme.

## Si Windows affiche un avertissement

Les programmes ne portent pas de signature d'éditeur reconnue. Windows peut donc afficher « Windows a protégé votre ordinateur ». Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Mises à jour

Au démarrage, MatosDEX regarde s'il existe une version plus récente. Sans Internet, il ignore simplement la vérification. Le bouton « Chercher une mise à jour » dans les paramètres permet de la faire à la main. La mise à jour conserve votre base.

## À propos

MatosDEX est une version modifiée de Testrens, créé par Méon Mikael. La licence, incluse avec l'application, interdit notamment l'usage commercial.