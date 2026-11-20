# Bienvenue dans le wiki CPM

CPM — Content’s Pack Modifier — est un éditeur de packs DynamX avec une interface de bureau. Ce wiki explique les actions à faire dans l’application. Pour la syntaxe et la signification des paramètres du jeu, consulter le [wiki DynamX](https://wiki.dynamx.fr/fr/).

## Par où commencer ?

| Votre objectif | Guide |
| --- | --- |
| Installer CPM et ouvrir un pack | [[Premiers pas|Premiers-pas]] |
| Créer un véhicule et importer OBJ, MTL et textures | [[Création guidée|Creation-guidee]] |
| Vérifier les roues, le volant et les collisions | [[Aperçu 3D et collisions|Preview-3D-et-collisions]] |
| Ajouter des paramètres et prendre en charge un addon | [[Propriétés et addons|Proprietes-et-addons]] |
| Enregistrer un dossier, ZIP ou DNXPACK | [[Exporter un pack|Exporter-un-pack]] |
| Publier sur un serveur OpenMPS | [[OpenMPS|OpenMPS]] |

## À savoir avant de travailler

Les modifications sont préparées dans l’éditeur. Utiliser **File → Exporter** pour les enregistrer dans une sortie choisie. Conserver une copie du pack d’origine. L’export habituel fonctionne sans OpenMPS.

Les guides décrivent la branche principale `rust-workspace` ; certaines fonctions peuvent être absentes d’une ancienne release. Télécharger une version publiée dans les [releases](https://github.com/Florent-Marc/cpm/releases), ou suivre le guide de compilation des premiers pas. Le programme Rust ne nécessite pas Java pour son utilisation.

## Aide et problèmes

- **Aide CPM** dans l’application ouvre ce wiki ; **Wiki** ouvre la documentation DynamX. Le bouton Aide CPM apparaît dans les compilations qui incluent cet ajout.
- **Outils → Diagnostic** indique les paramètres et références à corriger.
- **Report bug** ouvre GitHub pour préparer une issue. Préciser la version de CPM, les étapes et le message d’erreur ; éviter de joindre un pack privé sans l’avoir vérifié.
- [Code source et documentation technique](https://github.com/Florent-Marc/cpm).
