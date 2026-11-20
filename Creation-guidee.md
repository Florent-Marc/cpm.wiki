# Créer un véhicule avec l’assistant

## 1. Choisir l’objet

Ouvrir **File → Créer**, ou le crayon à côté de **Configurations → Créer une configuration**. Choisir le type et un nom court, par exemple `transit` : CPM ajoute le préfixe et l’extension attendus (`vehicle_transit.dynx`). Le nom affiché en jeu se règle séparément.

Sans pack ouvert, l’assistant peut préparer un nouveau pack pour un objet avec modèle. Renseigner son nom interne, sa version, sa description et `DcFileVersion`. Les étapes dépendent du type : un moteur ne demande pas de modèle et une roue ne demande pas d’emplacements de roues.

## 2. Importer le modèle

Choisir un OBJ déjà présent dans le pack, ou sélectionner un OBJ externe, ses MTL et les images utilisées. **Ajouter** complète la sélection ; il est possible de sélectionner plusieurs textures. Les chemins choisis restent visibles.

L’OBJ décrit la forme ; le MTL décrit les matériaux et leurs textures. Sélectionner les dépendances demandées lorsqu’un fichier manque. Deux ressources de même nom sont refusées si leur association est ambiguë. CPM prépare des copies et adapte les chemins dans ces copies. Les ressources originales restent intactes.

**Importer sans matériaux ni textures** retire les références de matériaux de la copie importée. Les options MTL complexes ne sont pas prises en charge : utiliser des chemins simples lors de l’export depuis le logiciel 3D.

## 3. Régler les propriétés

Compléter les propriétés proposées. Survoler les paramètres pour lire les descriptions. Les valeurs physiques de départ sont des exemples à ajuster ; elles ne sont pas calculées automatiquement depuis l’OBJ.

**Continuer en brouillon** permet de compléter les paramètres plus tard ; les erreurs obligatoires resteront à corriger avant l’export.

## 4. Assembler le véhicule

- **Roues** : réutiliser une roue du pack, importer une configuration externe et ses ressources, créer une roue, ou reporter cette étape. Chaque emplacement possède sa position et ses options (motrice, directrice, côté droit, frein à main).
- **Moteur** : réutiliser une configuration ou créer un moteur de départ. Adapter la courbe et les rapports au véhicule.
- **Sons** : relier une configuration existante ; l’assistant ne crée pas les événements audio.
- **Siège et volant** : ajouter éventuellement un siège conducteur et une pièce de volant dont le nom correspond à l’OBJ.
- **Collision** : ajouter une boîte simple et régler son centre et ses demi-dimensions. Ce choix désactive les collisions complexes pour utiliser cette boîte.

Dans la configuration DynamX, X correspond à gauche/droite, Y à avant/arrière et Z à la hauteur. Les positions initiales sont à ajuster dans la preview.

## 5. Vérifier et créer

Le récapitulatif liste les configurations et ressources qui seront ajoutées. **Précédent** permet de corriger les choix. Cliquer sur **Créer dans l’éditeur** pour ajouter le lot ; un conflit de chemin est signalé sans remplacement automatique.

Ouvrir ensuite **Aperçu 3D**, vérifier les textures et l’assemblage, puis **File → Exporter** pour enregistrer le pack. Tester ensuite le résultat dans DynamX.

[Aperçu et collisions](https://github.com/Florent-Marc/cpm/wiki/Preview-3D-et-collisions) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
