# Text Editor

[base](README.md) · [Nederlands](../../../nl/components/basic/text.md) · [English](../../../en/components/basic/text.md) · [Deutsch](../../../de/components/basic/text.md) · [Español](../../../es/components/basic/text.md)

Utilisez **Text Editor** pour des listes, des liens, des variables ou une mise en forme plus poussée. Vous pouvez mettre en forme le texte dans l’éditeur ou l’écrire en **Markdown**. Pour une introduction ou un paragraphe simple, utilisez [Paragraph](../get-started/paragraph.md).

## Trouver le composant

Ouvrez la page dans l’éditeur du CMS. Dans le **Navigator**, à droite, cliquez sur le bouton d’ajout de composant à côté de la page ou du groupe. Recherchez **Text Editor** et cliquez sur **+** en bas à droite de sa vignette. [Ajouter et organiser des composants](../../editor/manage-components.md)

![La carte Text Editor dans le sélecteur néerlandais, avec le bouton plus en bas à droite.](../../../assets/screenshots/components/text/picker.nl.jpg)

## Renseigner le texte

1. Ajoutez **Text Editor** à l’endroit voulu.
2. Saisissez votre texte dans le champ de contenu.
3. Contrôlez sa lisibilité et sa position dans l’aperçu du CMS.

## Limiter le nombre de lignes par appareil

Sélectionnez **Text Editor** dans le **Navigator**. Choisissez **Ordinateur**, **Tablette** ou **Mobile** en haut de l’éditeur et définissez le nombre de lignes visibles dans **Lines**. Laissez le champ vide pour conserver la valeur héritée sur cet appareil. Vérifiez dans l’aperçu du CMS que le texte essentiel reste visible sur chaque écran.

![Dans Text Editor, le champ Lines se trouve sous l’éditeur de texte. Les onglets Desktop, Tablet et Mobile sont en haut.](../../../assets/screenshots/components/text/lines.nl.jpg)

## Insérer une variable

Une variable réserve une place à une valeur qui peut changer selon le visiteur. Utilisez par exemple `{{AccountManager_Name}}` pour afficher le nom de la personne qui suit le compte du client connecté.

1. Sélectionnez **Text Editor** dans le **Navigator** et ouvrez **Contenu**.
2. Dans la liste au-dessus du texte, choisissez la variable, par exemple **AccountManager_Name**.
3. Cliquez sur le bouton d’insertion (**Insert** en anglais). La variable est ajoutée à la fin, parfois sur une nouvelle ligne.
4. Déplacez-la à l’endroit voulu dans la phrase. Conservez le nom de la variable et les doubles accolades.
5. Contrôlez la phrase avec un compte de test qui a une valeur pour cette variable. Regardez aussi comment la phrase se lit lorsque la valeur manque.

Par exemple, écrivez `Votre contact est {{AccountManager_Name}}.` Avec le nom fictif *Alex Exemple*, le résultat est *Votre contact est Alex Exemple.*

![Dans Content, la variable AccountManager_Name et le bouton Insert se trouvent au-dessus d’une phrase contenant la variable entre doubles accolades.](../../../assets/screenshots/components/text/placeholder.en.jpg)

## Exemple

![Le texte est saisi dans Content. L’aperçu le montre sur la page.](../../../assets/screenshots/components/text/example.en.png)
