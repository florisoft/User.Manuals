# Niveau 3 · Des plantes pour chaque exposition

[Guide de démarrage](README.md) · [Nederlands](../../nl/quickstart/level-3.md) · [English](../../en/quickstart/level-3.md) · [Deutsch](../../de/quickstart/level-3.md) · [Español](../../es/quickstart/level-3.md)

Créez une page de catalogue avec deux accès à l’assortiment et une grille de produits sélectionnés. À gauche, une introduction et un bouton vers les plantes de soleil. À droite, une photo et un bouton vers les plantes d’ombre. Sur mobile, les blocs se superposent. La grille de produits reste sous les deux blocs sur tous les écrans. Préparez une photo, l’adresse de deux pages de catégorie existantes et une offre qui contient des produits. Adaptez les exemples à votre assortiment.

## 1. Créer la page

1. Dans le menu de gestion de contenu du CMS, ouvrez **Des pages** et cliquez sur **+** au-dessus de la liste.
2. Saisissez *Des plantes pour chaque exposition* dans le champ du titre et vérifiez l’**URL**. Laissez **Sélectionner un modèle (facultatif)** vide et **Visible dans la navigation** décoché pour cette page d’exercice.
3. Cliquez sur **Envoyer**. Ouvrez la page via le bouton fléché de sa ligne. [Créer une page](../pages/manage-pages.md#créer-une-page)

## 2. Construire la structure dans le Navigator

1. Cliquez sur le bouton d’ajout de composant à côté du nom de la page. Recherchez **Header**, cliquez sur **+**, puis sélectionnez le composant. Saisissez **Des plantes pour chaque exposition** et choisissez le niveau **H1**.
2. Ajoutez un **Layout** sous Header à l’aide du bouton à côté du nom de la page. Avec le bouton à côté de ce Layout, ajoutez deux autres Layouts à l’intérieur. Ils doivent avoir le même retrait.
3. Ajoutez les composants du tableau à l’aide du bouton du Layout imbriqué correspondant. Vérifiez leur ordre dans le **Navigator**. [Imbriquer des Layouts](../components/basic/layout.md#imbriquer-des-layouts-dans-une-section)

| Position | Composant | Contenu ou réglage |
| --- | --- | --- |
| Premier Layout imbriqué | **Paragraph** | *Votre jardin ou balcon reçoit-il beaucoup de soleil ? Découvrez les plantes adaptées aux endroits ensoleillés ou celles qui poussent bien à l’ombre.* |
| Premier Layout, sous le texte | **Button** | **Voir les plantes de soleil**, avec un lien vers votre catégorie de plantes de soleil. |
| Second Layout imbriqué | **Image** | Avec **Changer l'image**, choisissez une photo de plantes à l’ombre. [Image](../components/media/image.md) |
| Second Layout, sous la photo | **Button** | **Voir les plantes d’ombre**, avec un lien vers votre catégorie de plantes d’ombre. |

**Astuce :** donnez aux deux Layouts imbriqués des noms faciles à reconnaître, par exemple *Plantes de soleil* et *Plantes d’ombre*. Utilisez **Nom d’identification** dans l’onglet avec l’icône d’engrenage. Vous retrouverez facilement le bon bloc en réglant sa largeur.

## 3. Adapter la disposition à chaque écran

1. En haut de l’éditeur, choisissez l’affichage sur ordinateur et sélectionnez le Layout extérieur. Ouvrez **Disposition**, choisissez **Flexbox** dans **Type de disposition** et une disposition en ligne dans **Direction flex**.
2. Dans le premier Layout imbriqué, ouvrez **Disposition** et réglez **Largeur de colonne** sur **8**. Pour le second, choisissez **4**. Pour modifier la largeur de toute la section, sélectionnez le Layout extérieur et utilisez **Format**.
3. Réglez chaque Layout imbriqué sur **Flexbox** en colonne pour placer chaque bouton sous le texte ou la photo. Vérifiez dans l’aperçu sur ordinateur que le texte occupe plus de place que la photo.
4. Choisissez **Mobile**, sélectionnez le Layout extérieur et cliquez sur la flèche vers le bas dans **Direction flex**. Vérifiez que le texte précède la photo. Vérifiez aussi l’espace disponible sur tablette. [Adapter la disposition aux mobiles](../components/basic/layout.md#adapter-la-disposition-aux-mobiles)



Pour qu’un bouton occupe toute la largeur disponible sur mobile, sélectionnez **Button** sur **Mobile** et activez **FullWidth**. Vérifiez les deux boutons dans l’aperçu mobile.

Pour réinitialiser un réglage sur Mobile, utilisez le bouton à côté du réglage. Mobile reprend alors la valeur de Tablette si elle existe, ou celle d’Ordinateur.

Si les deux blocs sont trop proches sur **Mobile**, sélectionnez le Layout extérieur, ouvrez **Disposition** et ajustez l’espacement entre les éléments. Vérifiez l’écart dans l’aperçu mobile du CMS.

![Les réglages d’espacement en néerlandais affichent Désactivé, S, M, L et l’option personnalisée.](../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

## 4. Mettre des produits en avant avec ProductsDisplay

1. Dans le **Navigator**, ajoutez **ProductsDisplay** sous le Layout extérieur avec le bouton à côté du nom de la page. Le Layout extérieur et ProductsDisplay doivent être au même niveau.
2. Sélectionnez **ProductsDisplay** et cliquez sur le bouton de choix de l’offre dans l’aperçu du CMS. Dans l’aperçu néerlandais, ce bouton s’appelle **Aanbod**.
3. Sélectionnez l’offre voulue et cliquez sur **Enregistrer l'offre dans l'affichage de produits**. Vérifiez sous **QueryParams** que les filtres de votre offre s’affichent. [Choisir et enregistrer une offre](../components/get-started/products-display.md#choisir-et-enregistrer-une-offre)
4. Donnez à la section le titre **Plantes sélectionnées**. Réglez **AantalPartijen** sur **3**, choisissez **Grille** dans les réglages de disposition et conservez le **Format** par défaut. Un lot est un groupe de produits de l’assortiment de la boutique.

![Le bouton Aanbod ouvre le choix de l’offre dans l’aperçu néerlandais du CMS.](../../assets/screenshots/components/products-display/offer-picker.nl.jpg)

## 5. Contrôler et enregistrer

1. Dans l’aperçu, cliquez sur les deux boutons et vérifiez que chacun ouvre la bonne catégorie.
2. Vérifiez sur ordinateur et sur mobile que les produits sélectionnés apparaissent sous les deux blocs et que les cartes restent lisibles.
3. Cliquez sur **Enregistrer** (icône de disquette). Votre page de catalogue est enregistrée comme brouillon dans le CMS. [Enregistrer et publier](../pages/save-publish.md)
