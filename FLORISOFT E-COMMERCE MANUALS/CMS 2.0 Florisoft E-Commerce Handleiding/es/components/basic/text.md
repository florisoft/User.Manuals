# Text Editor

[Básico](README.md) · [Nederlands](../../../nl/components/basic/text.md) · [English](../../../en/components/basic/text.md) · [Deutsch](../../../de/components/basic/text.md) · [Français](../../../fr/components/basic/text.md)

Usa **Text Editor** si necesitas más opciones de formato, como listas, enlaces o marcadores de posición. Da formato al texto en el editor o escríbelo en **Markdown**. Para un párrafo sencillo o una introducción breve, usa [Paragraph](../get-started/paragraph.md).

## Buscar el componente

Abre la página en el editor del CMS. En **Navigator**, a la derecha, pulsa el botón para añadir un componente junto a la página o al grupo. Busca **Text Editor** y pulsa **+** en la esquina inferior derecha de su tarjeta. [Añadir y ordenar componentes](../../editor/manage-components.md)

![La tarjeta Text Editor en el selector neerlandés, con el botón más en la esquina inferior derecha.](../../../assets/screenshots/components/text/picker.nl.jpg)

## Escribir el texto

1. Añade **Text Editor** donde quieras colocar el contenido.
2. Escribe el texto en el campo de contenido.
3. Comprueba en la vista previa del CMS que se lee bien y aparece donde esperas.

## Limitar el número de líneas por dispositivo

Selecciona **Text Editor** en **Navigator**. Elige **Escritorio**, **Tableta** o **Móvil** en la parte superior y ajusta el número de líneas visibles en **Lines**. Deja el campo vacío si quieres mantener el valor heredado para ese dispositivo. Comprueba en la vista previa del CMS que el texto principal se vea en cada tamaño de pantalla.

![En Text Editor, el campo Lines está bajo el editor de texto. Arriba aparecen Desktop, Tablet y Mobile.](../../../assets/screenshots/components/text/lines.nl.jpg)

## Insertar un marcador de posición

Un marcador reserva un lugar para un valor que puede cambiar según el visitante. Usa, por ejemplo, `{{AccountManager_Name}}` para mostrar el nombre de la persona de contacto del cliente que ha iniciado sesión.

1. Selecciona **Text Editor** en **Navigator** y abre **Contenido**.
2. En la lista de encima del texto, elige una variable, como **AccountManager_Name**.
3. Pulsa el botón de inserción (**Insert** en inglés). El marcador se añade al final y puede aparecer en una línea nueva.
4. Muévelo al lugar que quieras de la frase. Conserva el nombre de la variable y las llaves dobles.
5. Revisa el texto con una cuenta de prueba que tenga valor para ese marcador. Comprueba también cómo queda la frase si falta ese dato.

Por ejemplo, escribe `Tu persona de contacto es {{AccountManager_Name}}.` Con el nombre ficticio *Alex Ejemplo*, se muestra *Tu persona de contacto es Alex Ejemplo.*

![En Content, la variable AccountManager_Name y el botón Insert aparecen sobre una frase con el marcador entre llaves dobles.](../../../assets/screenshots/components/text/placeholder.en.jpg)

## Ejemplo

![El texto se introduce en Content y aparece en la página en la vista previa.](../../../assets/screenshots/components/text/example.en.png)
