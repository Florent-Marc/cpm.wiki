# Installer CPM et ouvrir son premier pack

## Installer sous Windows

1. Ouvrir les [releases CPM](https://github.com/Florent-Marc/cpm/releases).
2. Choisir l’installateur Windows 10/11 x64 ou l’exécutable portable proposé dans la release.
3. Lancer CPM. Java et Rust ne sont pas nécessaires pour utiliser une version déjà compilée.

La version apparaît en bas à droite. Les guides de ce wiki suivent la branche `rust-workspace` ; une ancienne release peut proposer moins de fonctions. Le programme crée ses fichiers de propriétés et d’historique à côté de l’exécutable : utiliser un emplacement accessible en écriture.

## Ouvrir un pack

Dans **File → Importer**, choisir un fichier `.dynx`, un dossier de pack, un `.dnxpack`, un `.zip` ou un `.rar` non chiffré. Pour un pack complet, `pack_info.dynx` doit se trouver à sa racine. Une archive contenant seulement un dossier parent supplémentaire doit être réorganisée pour respecter cette structure.

Le panneau **Configurations** classe les fichiers par type. Le chemin complet est disponible au survol ; les préfixes et extensions sont masqués dans les noms affichés. Cliquer sur une configuration puis sur ses sections pour les rejoindre au centre. **File → Ouvrir récent** conserve jusqu’à cinq packs différents.

Le petit **+** ajoute un paramètre et **−** le supprime. Les champs rouges signalent une erreur selon le catalogue actif. Passer la souris sur un paramètre pour lire sa description.

Après les changements, utiliser **File → Exporter**. La navigation entre les configurations conserve les changements en mémoire ; elle ne les enregistre pas à elle seule.

## Compiler la branche actuelle

Pour les développeurs : installer Rust stable 1.95 ou supérieur, ouvrir un terminal à la racine du dépôt puis lancer :

```sh
cargo run -p cpm-app
```

Si Windows ne reconnaît pas Cargo, vérifier l’installation de Rust et rouvrir entièrement le terminal ou l’IDE après l’installation. La compilation Windows nécessite les outils Visual Studio C++ et le Windows SDK. Sous Linux, il faut un bureau avec OpenGL et un portail XDG pour les sélecteurs. Les binaires prêts à installer actuellement documentés dans le projet ciblent Windows x64.

## Ensuite

[Créer un objet](https://github.com/Florent-Marc/cpm/wiki/Creation-guidee) · [Exporter](https://github.com/Florent-Marc/cpm/wiki/Exporter-un-pack) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
