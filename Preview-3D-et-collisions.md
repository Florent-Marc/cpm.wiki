# Aperçu 3D : modèles, roues et collisions

## Ouvrir et naviguer

Ouvrir une configuration qui référence un OBJ présent dans le pack, puis cliquer sur **Aperçu 3D**, à côté du nom du fichier. **Outils → Modèles** permet aussi de parcourir les OBJ, y compris ceux sans configuration. L’aperçu brut d’un OBJ ne dispose pas d’une configuration dans laquelle enregistrer des manipulations.

| Action | Contrôle |
| --- | --- |
| Tourner autour du modèle | Glisser avec le bouton gauche en mode orbite |
| Zoomer | Molette |
| Déplacer la vue | Glisser avec le bouton droit |
| Revenir à une vue lisible | Recentrer, Face, Côté ou Dessus |
| Masquer une pièce | Décocher sa ligne dans Pièces |
| Ne voir qu’une pièce | Isoler |

**Afficher les textures** active les matériaux et textures diffuses MTL. Le sélecteur de variantes apparaît si plusieurs variantes sont disponibles. **Actualisation automatique** recharge la vue après une courte pause de saisie. Les avertissements indiquent les ressources absentes ou non prises en charge.

## Afficher les roues et le volant

Depuis une configuration de véhicule, CPM assemble les configurations de roues accessibles dans le pack et la pièce du volant, avec leurs positions et échelles. Une référence absente ne peut pas être affichée. L’aperçu reste statique : il ne simule ni la physique, ni le braquage animé.

## Déplacer une boîte de collision

1. Cocher **Afficher les collisions** : les boîtes déclarées dans les sections Shape sont affichées en fil de fer.
2. Sélectionner la section de la boîte dans l’éditeur, ou cliquer sur la boîte dans la vue en mode orbite.
3. Choisir **Déplacer** dans la barre de l’aperçu.
4. Faire glisser l’extrémité d’une flèche sur l’axe souhaité. Relâcher pour appliquer la valeur à la configuration.

Le déplacement nécessite une Position explicite et valide. Les flèches suivent les axes de la configuration et tiennent compte de `ScaleModifier`. Si un axe est dirigé vers la caméra, choisir une vue Face, Côté ou Dessus.

## Agrandir ou réduire une boîte

Sélectionner une Shape de type **BOX**, choisir **Taille (boîte)**, puis faire glisser l’extrémité d’une flèche. Les valeurs correspondent aux demi-dimensions ; elles restent positives. La grille facultative arrondit le déplacement au pas choisi.

**Échap** annule le geste en cours. **Ctrl+Z** annule une manipulation déjà appliquée. Utiliser **File → Exporter** pour conserver les changements dans un pack enregistré.

## Limites et dépannage

- Les collisions générées automatiquement ne sont pas affichées ; seules les boîtes déclarées prises en charge sont visibles.
- **Taille (boîte)** concerne les BOX, pas les roues ni les autres formes.
- Le volant placé automatiquement depuis l’OBJ doit recevoir une Position adaptée dans la configuration avant un déplacement manuel.
- Si la configuration change pendant un geste, attendre son actualisation et recommencer.
- Normal maps, shaders Minecraft et animations ne sont pas simulés. Le résultat doit être testé en jeu.

[Créer un véhicule](https://github.com/Florent-Marc/cpm/wiki/Creation-guidee) · [Exporter](https://github.com/Florent-Marc/cpm/wiki/Exporter-un-pack) · [Accueil](https://github.com/Florent-Marc/cpm/wiki)
