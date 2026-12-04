# Text

[Basic](README.md) · [Nederlands](../../../nl/components/basic/text.md) · [Deutsch](../../../de/components/basic/text.md) · [Français](../../../fr/components/basic/text.md) · [Español](../../../es/components/basic/text.md)

Use **Text** when you need more formatting options, such as lists, links, or placeholders. You can format the text in the editor or write it in **Markdown**. For a simple paragraph or short introduction, [Paragraph](../get-started/paragraph.md) is the easiest choice.

## Where to find this component

Open the page in the CMS editor. In **Navigator** on the right, click the add-component button beside the page or group. Search for **Text**. See [Add and arrange components](../../editor/manage-components.md) if you need help finding the controls.

![Text component tile with its icon in the center and the add button in the lower right.](../../../assets/screenshots/components/text/picker.en.jpg)

The **Text** tile in the component picker. Click **+** in the lower right to add the component.

## How to use it

1. Add **Text** where the copy belongs.
2. Enter your text in the content field.
3. Check that it is readable and appears in the right place in the page preview.

## Insert a placeholder

A placeholder marks a spot in your text for a value that can vary by visitor. For example, use `{{AccountManager_Name}}` to include the signed-in customer’s account manager name.

1. Select **Text** in **Navigator** and open **Content**.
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
