# Layout

[base](README.md) · [Nederlands](../../../nl/components/basic/layout.md) · [English](../../../en/components/basic/layout.md) · [Deutsch](../../../de/components/basic/layout.md) · [Español](../../../es/components/basic/layout.md)

**Layout** structure une page. Regroupez des composants, par exemple une image à côté d’un texte, ou appliquez un arrière-plan commun à toute une section. Vous pouvez imbriquer plusieurs Layouts dans un autre Layout. Chaque bloc peut alors avoir son propre contenu, sa largeur et sa disposition.

**Astuce : vous voulez créer une page rapidement ?** Choisissez des composants dans [Premiers pas](../get-started/README.md) et ajoutez-les directement sous la page dans le Navigator. Avec **Header**, **Paragraph** et **StockTiles**, vous pouvez créer une page d’accueil simple sans Layout. [Suivre le guide de niveau 1](../../quickstart/level-1.md).

## Trouver le composant

Ouvrez la page dans l’éditeur du CMS. Dans le **Navigator**, à droite, cliquez sur le bouton d’ajout de composant à côté de la page ou du groupe. Recherchez **Layout** et cliquez sur **+** en bas à droite de sa vignette. [Ajouter et organiser des composants](../../editor/manage-components.md)

![Vignette Layout dans le sélecteur. Le bouton d’ajout se trouve en bas à droite.](../../../assets/screenshots/components/layout/picker.en.jpg)

## Imbriquer des Layouts dans une section

1. Ajoutez un **Layout** pour toute la section. C’est le Layout extérieur.
2. Dans le **Navigator**, cliquez sur le bouton d’ajout à côté de ce Layout et ajoutez un autre **Layout** à l’intérieur.
3. Ajoutez de la même façon un second Layout à côté du premier. Vérifiez que les deux ont un niveau de retrait sous le Layout extérieur.
4. Cliquez sur le bouton d’ajout du premier Layout imbriqué et ajoutez [Paragraph](../get-started/paragraph.md) pour une courte explication.
5. Ajoutez [Image](../media/image.md) au second Layout imbriqué et choisissez une image. Pour un titre au-dessus du texte, ajoutez [Header](../get-started/header.md).

![Le Layout extérieur contient deux Layouts imbriqués. Le premier contient Paragraph, le second Image.](../../../assets/screenshots/components/layout/nested-layouts.en.jpg)

Utilisez le **Layout extérieur** pour disposer ensemble les Layouts imbriqués. Sélectionnez un **Layout imbriqué** pour régler sa largeur ou organiser son contenu.

**Astuce : donnez à vos Layouts des noms faciles à reconnaître.** Choisissez **Ordinateur** en haut de l’éditeur, sélectionnez le Layout et ouvrez l’onglet avec l’icône d’engrenage. Saisissez par exemple *Introduction* ou *Photo de la collection* dans **Nom d’identification**. Le nom apparaît à côté du composant dans le **Navigator**, ce qui facilite le repérage des Layouts imbriqués.

## Choisir entre Flexbox et la grille

Sélectionnez le Layout extérieur dans le **Navigator** et ouvrez **Disposition**. Dans **Type de disposition**, choisissez l’icône des colonnes pour **Flexbox** ou l’icône en quadrillage pour **Grille**.

| Type de disposition | Quand l’utiliser |
| --- | --- |
| **Flexbox** | Pour des éléments en ligne ou en colonne. Par exemple, placez un texte à côté d’une image ou empilez un titre, un texte et un bouton. |
| **Grille** | Pour des blocs répartis sur des lignes et des colonnes. Par exemple, alignez des cartes de catégorie selon un motif régulier. |

![Dans Layout type, l’icône de gauche sélectionne Flexbox.](../../../assets/screenshots/components/layout/flex-type.en.jpg)
![Dans Layout type, l’icône de droite sélectionne Grid.](../../../assets/screenshots/components/layout/grid-type.en.jpg)

Utilisez **Répartition** pour distribuer les éléments dans l’espace disponible et **Alignement** pour aligner leurs bords ou leurs centres.

Choisissez l’affichage sur ordinateur, **Tablette** ou **Mobile** en haut de l’éditeur. Ouvrez **Disposition** et réglez l’espacement entre les éléments pour cet écran. Choisissez **Désactivé**, **S**, **M**, **L** ou une valeur personnalisée. Pour une valeur personnalisée, saisissez par exemple `16px`. Dépliez le champ pour régler séparément l’écart entre les lignes et les colonnes. Vérifiez le résultat dans l’aperçu du CMS.

![Les réglages d’espacement en néerlandais affichent Désactivé, S, M, L et l’option personnalisée.](../../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

Avec **Flexbox**, utilisez **Direction flex** pour placer les éléments côte à côte ou les empiler. Utilisez **Retour à la ligne** pour décider s’ils peuvent passer à la ligne suivante quand l’espace manque. Avec **Grille**, réglez l’alignement et les espacements pour le quadrillage.

## Répartir la largeur entre Layouts imbriqués

1. Sélectionnez le premier Layout imbriqué dans le **Navigator**.
2. Ouvrez **Disposition** et réglez **Largeur de colonne** avec le curseur de **1** à **12** pour l’écran sélectionné.
3. Sélectionnez le Layout imbriqué suivant et choisissez sa propre valeur. Donnez des valeurs égales aux blocs qui doivent occuper le même espace. Augmentez la valeur du bloc qui doit occuper une plus grande part de la même ligne.
4. Vérifiez les proportions dans l’aperçu. Les espacements et la largeur d’écran disponible influencent la place de chaque bloc.

Les images montrent **Kolombreedte**, le libellé néerlandais de **Largeur de colonne**.

![En Flexbox, la largeur de colonne du premier Layout imbriqué est réglée sur 8.](../../../assets/screenshots/components/layout/column-width-flex.nl.jpg)
Dans cet exemple, choisissez une ligne **Flexbox**. Réglez le Layout imbriqué avec **Paragraph** sur **8** et celui avec **Image** sur **4**. Le texte occupe ainsi plus de place que l’image. Pour trois cartes de même largeur dans la **Grille**, utilisez les colonnes **1–4**, **5–8** et **9–12**.

### Placer un bloc dans la grille

Sélectionnez un Layout imbriqué dans un Layout extérieur de type **Grille**. Ouvrez **Disposition**, puis choisissez la première et la dernière colonne dans le réglage de largeur. Par exemple, sélectionnez les colonnes **3** à **10** pour centrer un bloc de huit colonnes. Passez sur **Tablette** ou **Mobile** pour définir une position différente. Vérifiez le résultat dans l’aperçu du CMS.

![Les colonnes 3 à 10 sont sélectionnées dans le réglage de largeur de colonne en néerlandais.](../../../assets/screenshots/components/layout/grid-column-range.nl.jpg)

Si le Layout extérieur se trouve directement sous la page, choisissez **S**, **M** ou **L** dans **Format**. L’option **Désactivé** est également disponible pour Layout. Pour répartir l’espace dans la section, sélectionnez un Layout imbriqué et réglez **Largeur de colonne** dans **Disposition**.

![Pour le Layout extérieur, le réglage de format affiche les options Désactivé, S, M et L. Désactivé est sélectionné.](../../../assets/screenshots/components/layout/direct-size.nl.jpg)

## Adapter la disposition aux mobiles

1. En haut de l’éditeur, choisissez l’affichage sur ordinateur et sélectionnez le Layout extérieur.
2. Ouvrez **Disposition**. Choisissez par exemple **Flexbox** en ligne pour afficher deux blocs côte à côte.
3. Choisissez **Mobile** en haut de l’éditeur et rouvrez **Disposition** sur le même composant.
4. Dans **Direction flex**, cliquez sur la flèche vers le bas pour choisir la colonne. Les blocs s’empilent sur mobile.
5. Contrôlez aussi la tablette. Pour chaque taille, vérifiez l’ordre, la largeur du texte et les espacements. Ajustez la largeur de colonne pour la taille sélectionnée si nécessaire.

![Dans les réglages mobiles, la flèche vers le bas sélectionne la disposition en colonne.](../../../assets/screenshots/components/layout/mobile-direction.en.jpg)

Si vous avez défini une valeur sur **Tablette** ou **Mobile**, utilisez le bouton de réinitialisation à côté du réglage pour rétablir la valeur héritée. **Tablette** reprend la valeur d’**Ordinateur**. **Mobile** reprend celle de **Tablette** si elle est définie, puis celle d’**Ordinateur** à défaut. Cela s’applique aussi aux marges intérieures et extérieures.

Voir aussi [Tailles d’écran et visibilité](../../editor/device-visibility.md) et [Mettre en forme un composant](../../editor/component-styling.md).

**Astuce : utilisez un Layout pour espacer les colonnes.** Dans une ligne Flexbox ou une grille, insérez un Layout imbriqué vide entre deux Layouts remplis. Dans **Largeur de colonne**, donnez-lui par exemple **2** unités sur **12**, et **5** à chacun des autres blocs. Pour un espacement vertical, utilisez l’onglet avec l’icône de palette pour régler l’espacement intérieur ou extérieur d’un composant. Vérifiez dans l’aperçu du CMS si la colonne vide est utile sur mobile.

**Astuce : permettez aux visiteurs de faire défiler vos colonnes sur mobile.** Placez vos Layouts dans un **Slider**, à raison d’un bloc par diapositive. Affichez par exemple **3** diapositives sur ordinateur et **1** sur mobile. Les blocs apparaissent côte à côte sur ordinateur et se parcourent d’un glissement de doigt sur mobile. [Placer des Layouts dans un Slider](../navigation/slider.md#placer-des-layouts-dans-un-slider)

## Définir un lien par langue

1. Sélectionnez **Layout** dans le **Navigator** et ouvrez la section du lien.
2. Sélectionnez la langue sous **Modifier les traductions**.
3. Indiquez la destination dans **Adresse du lien**, dans la colonne de la langue concernée. Répétez pour les langues qui ont besoin d’une autre destination.
4. Ouvrez l’aperçu du CMS dans chaque langue et cliquez sur le bloc pour vérifier le lien.

![L’écran des traductions affiche des adresses différentes pour le néerlandais et l’allemand.](../../../assets/screenshots/components/layout/translated-link.en.jpg)

## Superposer une couleur à l’arrière-plan

1. Sélectionnez le Layout et ouvrez l’onglet de style avec l’icône de palette.
2. Dans **Arrière-plan**, ouvrez **Propriétés de superposition** et choisissez une **Couleur de superposition**.
3. Réglez l’**Opacité de superposition**. À **0 %**, la couche est transparente. À **100 %**, elle est opaque. Essayez **45 %** et vérifiez que le texte sur l’image reste lisible.

![Le curseur Overlay opacity est réglé sur 45 %.](../../../assets/screenshots/components/layout/overlay-opacity.en.jpg)

## Ajouter une vidéo d’arrière-plan

1. Ouvrez **Médias** dans les réglages du **Layout**.
2. Utilisez **Changer le média** pour choisir un fichier vidéo dans la médiathèque ou indiquez l’**URL de la vidéo**.
3. Si nécessaire, choisissez une **Image d’aperçu** lorsque le réglage est disponible.
4. Vérifiez dans l’aperçu du CMS que la vidéo apparaît et que le contenu du bloc reste lisible.

![Les réglages Média de Layout en néerlandais affichent le bouton de changement de média, le sélecteur de position et le champ Video URL.](../../../assets/screenshots/components/layout/background-video.nl.jpg)

## Positionner une image d’arrière-plan

Sélectionnez le **Layout** et ouvrez **Média** dans l’onglet avec les curseurs. Sélectionnez une image avec le bouton de changement de média. Dans le sélecteur de position, cliquez ou faites glisser le repère à l’endroit voulu, ou renseignez **X %** et **Y %**. Vérifiez dans l’aperçu du CMS quelle partie de l’image reste visible.

![Le repère du sélecteur de position est à droite du centre.](../../../assets/screenshots/components/layout/background-position.nl.jpg)
