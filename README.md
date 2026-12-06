# MatosDEX — téléchargements

MatosDEX est une application Windows d'entraînement à la reconnaissance de matériel à partir de photos. Elle existe en **trois versions**. Téléchargez-les dans [Releases](../../releases/latest).

## Quelle version choisir ?

À chaque publication, trois fichiers sont proposés. **Si vous hésitez, prenez l'Autonome** : c'est la version par défaut.

| | **Autonome** (par défaut) | **Portable** | **Installateur** |
|---|---|---|---|
| Fichier | `MatosDEX-autonome.exe` (environ 1,7 Go) | `MatosDEX-portable.exe` (environ 18 Mo) | `MatosDEX_…_x64-setup.exe` (environ 6 Mo) |
| Base de photos | **Incluse**, prête à l'emploi | Non incluse | Non incluse |
| Comparaison d'images | Incluse | Non incluse | Non incluse |
| Installation | Aucune : on double-clique | Aucune : on double-clique | Assistant d'installation, **sans droits administrateur** |
| Où il écrit sur l'ordinateur | Dans votre dossier utilisateur, au premier lancement (cela peut prendre plusieurs minutes) | Dans votre dossier utilisateur ; avec un dossier `donnees` créé à côté du programme, tout reste avec lui (utile pour une clé USB) | Uniquement dans son dossier d'installation (dossier `donnees` à côté du programme) |
| Pour qui | Votre **ordinateur personnel** | Un PC où vous avez déjà une base de photos, ou une clé USB | Un ordinateur **protégé par un antivirus** ou géré par quelqu'un d'autre |

**En résumé**
- Vous voulez tout avoir tout de suite sur votre PC : prenez **Autonome**.
- Vous avez déjà vos photos (ou voulez emporter le programme sur une clé USB) : prenez **Portable**, un petit fichier à placer dans un dossier où vous pouvez écrire.
- Vous êtes sur un poste surveillé (travail, école, antivirus strict) ou sans accès Internet : prenez **Installateur**. Il ne crée pas de dossiers cachés ailleurs et n'extrait aucune grosse archive au premier lancement, ce qui évite de déclencher certains antivirus. Aucun antivirus n'est garanti : les programmes ne sont pas signés par un éditeur reconnu.

## Avec le Portable ou l'installateur : ajouter la base de photos

Le Portable et l'installateur ne contiennent aucune photo. Pour en ajouter, utilisez les boutons d'import et d'export de l'application pour partager les images et fiches : importez la base exportée depuis une autre installation, ou placez un dossier `Images` à côté du programme. Pour emporter vos listes et vos paramètres avec le programme (par exemple sur une clé USB), créez un dossier `donnees` à côté de l'exécutable : l'application y rangera tout. La comparaison d'images demande en plus les fichiers SigLIP et ONNX Runtime dans un dossier `siglip` à côté du programme.

## Si Windows affiche un avertissement

Les programmes ne portent pas de signature d'éditeur reconnue. Windows peut donc afficher « Windows a protégé votre ordinateur ». Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Mises à jour

Au démarrage, MatosDEX regarde s'il existe une version plus récente. Sans Internet, il ignore simplement la vérification. Le bouton « Chercher une mise à jour » dans les paramètres permet de la faire à la main. La mise à jour conserve votre base.

## À propos

MatosDEX est une version modifiée de Testrens, créé par Méon Mikael. La licence, incluse avec l'application, interdit notamment l'usage commercial.
