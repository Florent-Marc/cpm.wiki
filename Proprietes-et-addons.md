# Personnaliser les propriétés et les addons

## Ajouter ou retirer un paramètre

Le **+** au-dessus des propriétés de la racine ou d’une section propose les paramètres absents adaptés à cette configuration. Les obligatoires sont proposés en premier. Pour un champ inconnu du catalogue, utiliser l’ajout personnalisé et renseigner son nom et sa valeur. Le **−** retire le paramètre choisi.

Un paramètre obligatoire manquant ou une valeur invalide peut bloquer l’export. **Outils → Diagnostic** aide à retrouver le fichier et la section concernés.

## Définir le comportement d’un paramètre

Ouvrir **Propriétés**, choisir le catalogue, la règle de fichier/section, puis le paramètre. On peut régler :

- Son type : texte, entier, décimal, booléen, vecteur, quaternion, ressource, liste ou choix prédéfinis.
- Son caractère obligatoire et l’autorisation d’une valeur vide.
- Sa sévérité : erreur, avertissement ou ignorer.
- Sa valeur par défaut facultative.
- Sa description, visible au survol dans l’éditeur.

**Enregistrer et appliquer** sauvegarde les définitions et revalide les fichiers ouverts. Une valeur par défaut est une suggestion pour l’ajout : elle ne remplit pas automatiquement les packs existants. Un paramètre facultatif est tout de même vérifié s’il est présent.

Le rouge signale une erreur ; le jaune un avertissement qui ne bloque pas l’export. Les définitions invalides du catalogue sont aussi signalées dans cette fenêtre. Les champs numériques refusent les textes incompatibles ; terminer une saisie provisoire comme `-` avant l’export.

## Limiter un addon aux véhicules ou aux armures

Chaque règle peut cibler un motif de fichier, par exemple `vehicle_*.dynx` pour les véhicules ou `armor_*.dynx` pour les armures. Une règle sans motif de section vise la racine ; `section_pattern` cible une section, éventuellement limitée par `parent_pattern`. Vérifier les préfixes réels utilisés par votre addon.

Exemple de définition fictive pour les véhicules — à adapter aux vrais paramètres de l’addon :

```json
{
  "schema_version": 1,
  "label": "Mon addon",
  "rules": [{
    "file_pattern": "vehicle_*.dynx",
    "parameters": [{
      "name": "AddonPower",
      "variable_type": "decimal",
      "required": false,
      "severity": "error",
      "allow_empty": false,
      "default_value": "1.0",
      "description": "Valeur définie par mon addon."
    }]
  }]
}
```

## Où sont enregistrés les catalogues ?

Le dossier `properties/`, à côté de l’exécutable, contient `dynamx.json` et les JSON d’addons. CPM charge DynamX en premier, puis les addons par ordre alphabétique. Une définition de même nom et même portée peut remplacer une précédente : conserver une copie de ses catalogues personnalisés.

On peut créer ou importer un fichier d’addon depuis la fenêtre. Après ajout manuel dans le dossier, utiliser **Recharger le dossier** puis **Enregistrer et appliquer**, ou redémarrer CPM. Les fichiers invalides sont signalés. Le catalogue ne couvre pas tous les addons : vérifier les règles auprès de la documentation de l’addon et tester le pack dans le jeu.

[Exporter](https://github.com/Florent-Marc/cpm/wiki/Exporter-un-pack) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
