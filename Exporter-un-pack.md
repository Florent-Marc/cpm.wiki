# Exporter et conserver ses modifications

## Export classique, sans serveur

**File → Exporter** fonctionne sans OpenMPS. Pour un pack complet, CPM commence par un diagnostic. Cliquer sur une erreur pour rejoindre le fichier et le paramètre, corriger puis relancer le contrôle. Les erreurs bloquent l’export ; les avertissements doivent être vérifiés mais ne le bloquent pas.

## Choisir la destination

1. Cliquer sur **Parcourir…** pour choisir le dossier de destination. Le chemin reste visible et modifiable. Pour un premier essai, choisir un dossier distinct du pack source.
2. Choisir **Dossier**, **.zip** ou **.dnxpack**. CPM lit les RAR mais n’en crée pas.
3. Renseigner le nom de sortie : il désigne le dossier ou le fichier créé. L’extension d’archive est ajoutée automatiquement.
4. Vérifier le nom interne du pack, sa version et sa description. Le nom interne `PackName` est distinct du nom de sortie.
5. Vérifier le chemin final et lancer l’export.

**Remplacer la sortie si elle existe déjà** autorise le remplacement de la sortie précise affichée. Avec le même dossier parent, le même nom et le même format, cela peut remplacer le pack source : conserver une sauvegarde avant cette opération. Sans cette option, choisir une sortie qui n’existe pas.

## Ce que contient la sortie

Le pack exporté contient les configurations modifiées en mémoire, les ajouts et suppressions, ainsi que les modèles, textures, sons et autres ressources conservées. Changer de configuration dans l’éditeur ne suffit pas à enregistrer ces changements sur disque.

Lors du changement de nom interne, CPM adapte les références internes connues aux roues, moteurs et sons. Vérifier les références d’addons et celles situées dans d’autres packs. La description est enregistrée comme champ complémentaire ; DynamX peut l’ignorer.

Un `.dynx` ouvert seul s’enregistre avec un sélecteur de fichier de sortie ; l’export individuel refuse de remplacer un fichier existant. Pour travailler sur toutes les ressources, ouvrir le pack complet.

## En cas d’erreur

Lire le diagnostic plutôt que retirer au hasard des obligations du catalogue. Vérifier notamment les métadonnées de `pack_info.dynx`, les modèles et les références de configurations. Un addon peut nécessiter son catalogue spécifique. Après export, rouvrir la sortie et tester le pack dans la version de DynamX visée.

[Propriétés et addons](https://github.com/Florent-Marc/cpm/wiki/Proprietes-et-addons) · [OpenMPS](https://github.com/Florent-Marc/cpm/wiki/OpenMPS) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
