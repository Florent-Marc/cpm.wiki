# Publier un pack avec OpenMPS

## Une option facultative

OpenMPS permet de distribuer les ressources depuis un serveur. **File → Exporter** reste utilisable sans compte ni connexion OpenMPS pour produire un dossier, un ZIP ou un DNXPACK.

L’intégration de CPM nécessite l’API d’administration `openmps-admin/1`, compatible avec le protocole MPS 1.3.0. Cette API est proposée dans la [pull request OpenMPS #1](https://github.com/gabidut/OpenMPS/pull/1). Au démarrage de ce wiki, cette PR est encore ouverte : le serveur OpenMPS d’origine doit recevoir ces changements avant de pouvoir être utilisé avec les commandes de publication de CPM.

## Préparer le serveur

Appliquer les changements de l’API sur une installation OpenMPS, lire son fichier `API.md`, configurer l’URL publique `SERVER_PUBLIC_URL`, puis créer un jeton sur le serveur :

```sh
php tools/api_token.php create CPM
```

Le jeton d’administration autorise CPM à publier. Il est différent de la clé MPS du jeu : cette dernière est destinée au fichier distribué aux joueurs. Ne jamais placer le jeton d’administration dans un pack. L’administration distante nécessite HTTPS ; HTTP est accepté seulement sur loopback pour les tests.

## Publier depuis CPM

1. Ouvrir le pack, puis **File → Publier sur OpenMPS…**. **Outils → OpenMPS…** permet aussi de consulter le serveur sans pack local.
2. Saisir l’URL et le jeton, puis **Tester la connexion / actualiser**. Un profil enregistre le nom et l’URL, pas le jeton : il faut le saisir à nouveau après redémarrage.
3. Choisir l’identifiant et la version, puis **Vérifier et préparer la publication**. Corriger les erreurs et lire les avertissements.
4. Vérifier la clé MPS du jeu, puis cliquer explicitement sur **Publier cette version sur OpenMPS**. Une version déjà publiée ne peut pas être remplacée par cette commande : choisir une nouvelle version.
5. Dans les versions distantes, **Télécharger le ZIP joueurs…** propose un fichier local dont CPM vérifie l’empreinte et les métadonnées. Choisir un nouveau nom si le fichier existe.

Après une coupure pendant l’envoi, actualiser les versions avant de réessayer : le serveur peut avoir terminé malgré la perte de la réponse.

## Ce qui change dans la copie publiée

CPM prépare une copie temporaire à partir des modifications en mémoire. Les ressources sont organisées sous `assets/<domaine>/` et les références connues sont adaptées dans cette copie. Le pack de travail conserve ses chemins. Les références particulières d’addons et les fichiers JSON/glTF déplacés peuvent nécessiter un contrôle manuel.

Le **ZIP joueurs** contient les configurations et `MpsRepositories.json`, pas toutes les ressources originales. La récupération d’un pack complet éditable depuis le serveur n’est pas encore implémentée. CPM ne déploie pas le serveur et n’installe rien dans Minecraft. Tester le résultat en jeu.

[Guide technique et patch serveur](https://github.com/Florent-Marc/cpm/blob/rust-workspace/docs/openmps.md) · [Export classique](https://github.com/Florent-Marc/cpm/wiki/Exporter-un-pack) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
