# Niveau 1 · Les plantes disponibles

[Guide de démarrage](README.md) · [Nederlands](../../nl/quickstart/level-1.md) · [English](../../en/quickstart/level-1.md) · [Deutsch](../../de/quickstart/level-1.md) · [Español](../../es/quickstart/level-1.md)

Créez une page d’accueil simple pour une pépinière. Les visiteurs découvrent en une phrase ce que vous cultivez et voient le stock disponible sous forme de vignettes. Utilisez une boutique qui dispose déjà de stock.

**Astuce :** cette page d’accueil peut être créée sans Layout. Ajoutez les composants de [Premiers pas](../components/get-started/README.md) directement sous la page. Dans l’aperçu, ils apparaissent les uns sous les autres, dans l’ordre du Navigator.

## 1. Créer la page

1. Dans le menu de gestion de contenu du CMS, ouvrez **Des pages** et cliquez sur **+** au-dessus de la liste.
2. Saisissez *Les plantes disponibles* dans le champ du titre et vérifiez l’**URL**. Laissez **Sélectionner un modèle (facultatif)** vide et **Visible dans la navigation** décoché pour cette page d’exercice.
3. Cliquez sur **Envoyer**. Ouvrez la nouvelle page via le bouton fléché de sa ligne. [Créer une page](../pages/manage-pages.md#créer-une-page)

## 2. Ajouter trois composants

Un composant est un élément de votre page, comme un titre ou un bouton. Pour en ajouter, utilisez le **Navigator** à droite.

1. Cliquez sur le bouton d’ajout de composant à côté du nom de la page.
2. Recherchez le composant et cliquez sur **+** sur sa vignette.
3. Sélectionnez le composant dans le Navigator et complétez-le en vous aidant du tableau. Répétez pour chacun des trois composants.

![Le Navigator est à droite. Le repère 1 désigne le nom de la page.](../../assets/screenshots/guides/navigator.nl.png)

| Ordre | Composant | Contenu ou réglage |
| --- | --- | --- |
| 1 | **Header** | **Les plantes disponibles**. Choisissez le niveau de titre **H1**. |
| 2 | **Paragraph** | *Nous cultivons des plantes de jardin. Retrouvez ci-dessous les plantes disponibles.* Laissez le nombre de colonnes à **1**. |
| 3 | **StockTiles** | Ouvrez ses réglages et conservez le **Format** par défaut. Les vignettes reprennent le stock disponible dans votre boutique. |

Adaptez l’expression *plantes de jardin* à votre production si nécessaire.

![Le réglage Size détermine la largeur de StockTiles. L’aperçu montre les vignettes sous le titre.](../../assets/screenshots/components/stock-tiles/example.en.png)

## 3. Contrôler et enregistrer

1. Dans l’aperçu du CMS, vérifiez que les vignettes figurent sous le paragraphe. En haut de l’éditeur, choisissez **Mobile** et vérifiez qu’elles sont faciles à lire et à toucher.
2. Dans l’aperçu, cliquez sur une vignette et vérifiez qu’elle ouvre la gamme correspondante. [StockTiles](../components/get-started/stock-tiles.md)
3. Cliquez sur **Enregistrer** (icône de disquette). Votre première page d’accueil est enregistrée comme brouillon dans le CMS. [Enregistrer et publier](../pages/save-publish.md)

Si la boutique d’exercice n’a pas encore de stock, utilisez un [Button](../components/navigation/button.md) intitulé **Voir les plantes disponibles** et reliez-le à votre page d’assortiment existante.

## Exercice en plus · Ajouter les horaires au pied de page

Dans le CMS, vous pouvez modifier les horaires à un seul endroit pour toutes les pages qui utilisent le même pied de page. Essayez dans le brouillon de votre pied de page.

1. Dans le menu du CMS, ouvrez la commande de modification du pied de page et sélectionnez **Footer** dans le Navigator. S’il manque, ajoutez-le au conteneur du pied de page. [Configurer le pied de page](../components/navigation/footer.md)
2. Ouvrez les horaires et saisissez *Horaires d’ouverture* dans **Titre**. Saisissez *Lundi* à gauche et *09:00–16:00* à droite.
3. Vérifiez que les horaires apparaissent en bas de l’aperçu. Cliquez sur **Enregistrer** pour conserver le brouillon.
