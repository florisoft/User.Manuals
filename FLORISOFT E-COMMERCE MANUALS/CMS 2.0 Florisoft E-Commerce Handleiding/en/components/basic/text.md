# Text Editor

[Basic](README.md) · [Nederlands](../../../nl/components/basic/text.md) · [Deutsch](../../../de/components/basic/text.md) · [Français](../../../fr/components/basic/text.md) · [Español](../../../es/components/basic/text.md)

Use **Text Editor** when you need more formatting options, such as lists, links, or placeholders. You can format the text in the editor or write it in **Markdown**. For a simple paragraph or short introduction, [Paragraph](../get-started/paragraph.md) is the easiest choice.

## Where to find this component

Open the page in the CMS editor. In **Navigator** on the right, click the add-component button beside the page or group. Search for **Text Editor**. See [Add and arrange components](../../editor/manage-components.md) if you need help finding the controls.

![The Text Editor tile in the Dutch component picker, with the add button in the lower-right corner.](../../../assets/screenshots/components/text/picker.nl.jpg)

## How to use it

1. Add **Text Editor** where the copy belongs.
2. Enter your text in the content field.
3. Check that it is readable and appears in the right place in the page preview.

## Limit the number of lines by device

Select **Text Editor** in **Navigator**. Choose **Desktop**, **Tablet**, or **Mobile** at the top and set **Lines** to the number of visible lines. Leave the field empty to use the inherited value for that device. Use the CMS preview to check that the most important text remains visible at each screen size.

![In Text Editor, Lines appears below the text editor, with Desktop, Tablet and Mobile at the top.](../../../assets/screenshots/components/text/lines.nl.jpg)

## Insert a placeholder

A placeholder marks a spot in your text for a value that can vary by visitor. For example, use `{{AccountManager_Name}}` to include the signed-in customer’s account manager name.

1. Select **Text Editor** in **Navigator** and open **Content**.
2. In the list above the text field, choose the variable you need, such as **AccountManager_Name**.
3. Click **Insert**. The placeholder is added at the end and may appear on a new line.
4. Move the placeholder where you want it in the sentence. Keep the variable name and the double braces intact.
5. Check the text with a test account that has a value for the placeholder. Also check how the sentence reads when the value is missing.

For example, write `Your account manager is {{AccountManager_Name}}.`. With the fictional name *Alex Example*, this reads *Your account manager is Alex Example.*

![Under Content, the AccountManager_Name variable and Insert button appear above a sentence that contains the placeholder in double braces.](../../../assets/screenshots/components/text/placeholder.en.jpg)

## Example

![The sample text is entered under Content. The preview shows the text on the page.](../../../assets/screenshots/components/text/example.en.png)

1. The sample text is entered under **Content**.
2. The preview shows the text on the page.
