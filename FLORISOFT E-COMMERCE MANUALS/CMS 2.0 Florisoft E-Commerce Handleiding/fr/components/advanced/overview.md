# Overview

[Avancé](README.md) · [Nederlands](../../../nl/components/advanced/overview.md) · [English](../../../en/components/advanced/overview.md) · [Deutsch](../../../de/components/advanced/overview.md) · [Español](../../../es/components/advanced/overview.md)

Utilisez **Overview** pour afficher sous forme de cartes les sous-pages d’une ou de plusieurs pages du CMS. Créez par exemple une page d’inspiration avec une carte par thème.

## Ajouter Overview

Ouvrez la page dans l’éditeur du CMS. Dans le **Navigator**, cliquez sur le bouton d’ajout à côté de la page ou du groupe. Sélectionnez **Overview** dans la catégorie avancée.

![La vignette Overview porte une icône à quatre carrés et un bouton plus en bas à droite.](../../../assets/screenshots/components/overview/picker.nl.jpg)

## Choisir les cartes à afficher

Créez le modèle de carte avant de l’associer. Ajoutez un **Layout**, placez-y un **Header** et ouvrez, pour chaque composant, l’onglet avec l’icône d’engrenage. Sous **Tag**, associez **Link** au Layout et **Title** au Header. Enregistrez le modèle. Chaque carte reprend ainsi le titre et le lien de la sous-page correspondante.

1. Dans la liste des pages du CMS, créez les sous-pages avec le bouton d’ajout de sous-page à côté de leur page parente.
2. Commencez sur **Ordinateur**. Sélectionnez **Overview**, puis choisissez une ou plusieurs pages parentes dont vous souhaitez afficher les sous-pages.
3. Dans **TemplateId**, choisissez le modèle de carte. Réglez ensuite le nombre maximal de cartes, le nombre par ligne, la pagination et l’espacement.
4. Passez sur **Tablette** et **Mobile** pour ajuster ces réglages à chaque écran. La sélection des pages parentes s’applique à tous les appareils.
5. Activez la pagination si les visiteurs doivent pouvoir parcourir plusieurs pages de cartes. Pour l’espacement, choisissez une valeur prédéfinie ou saisissez votre propre valeur.
6. Contrôlez la disposition et le contenu des cartes dans l’aperçu du CMS sur ordinateur et mobile. En mode édition, les cartes ne permettent pas d’ouvrir les sous-pages.
7. Une fois la page de récapitulatif et ses sous-pages publiées, ouvrez le récapitulatif dans la boutique. Cliquez sur les cartes pour vérifier qu’elles ouvrent les bonnes sous-pages.

La page qui contient **Overview** est exclue de son propre aperçu de cartes.

![Sur ordinateur, les réglages néerlandais d’Overview affichent la page parente, le modèle de carte, le nombre de cartes par ligne, la pagination et l’espacement.](../../../assets/screenshots/components/overview/settings-responsive.nl.jpg)

![Deux cartes Overview côte à côte, intitulées Planten voor schaduw et Planten voor zon.](../../../assets/screenshots/components/overview/cards-preview.nl.jpg)

Le modèle reprend pour chaque carte le titre de la sous-page correspondante.

[Créer et gérer une page](../../pages/manage-pages.md) · [Rendre cliquable l’image d’une carte](../../editor/page-tags.md#rendre-cliquable-limage-dune-carte)

## Ignorer des sous-pages

Sélectionnez **Overview** et ouvrez l’onglet avec l’engrenage. Dans **PageOffset**, indiquez le nombre de sous-pages à ignorer au début. Avec **1**, la liste commence à la deuxième sous-page. Avec **0**, elle commence à la première. Ce réglage s’applique avant la pagination. Vérifiez la première carte dans l’aperçu du CMS.

![Le champ PageOffset dans l’onglet avec l’engrenage.](../../../assets/screenshots/components/overview/page-offset.nl.jpg)
