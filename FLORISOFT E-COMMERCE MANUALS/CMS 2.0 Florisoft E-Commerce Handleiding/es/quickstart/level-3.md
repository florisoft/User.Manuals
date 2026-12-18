# Nivel 3 · Plantas para cada espacio

[Guía de inicio](README.md) · [Nederlands](../../nl/quickstart/level-3.md) · [English](../../en/quickstart/level-3.md) · [Deutsch](../../de/quickstart/level-3.md) · [Français](../../fr/quickstart/level-3.md)

Crea la página de inicio de un catálogo con dos accesos al surtido y una cuadrícula de productos destacados. A la izquierda irá una introducción con un botón hacia las plantas de sol. A la derecha irá una foto con un botón hacia las plantas de sombra. En el móvil, los bloques se colocan uno debajo del otro. La cuadrícula queda debajo en todos los tamaños de pantalla. Ten a mano una foto, las direcciones de dos páginas de categoría existentes y una oferta con productos. Adapta los textos al surtido.

## 1. Crear la página

1. En el menú de gestión de contenidos del CMS, abre **Páginas** y pulsa **+** encima de la lista.
2. Escribe *Plantas para cada espacio* en el campo del título y revisa la **URL**. Deja vacío **Seleccionar plantilla (opcional)** y sin marcar **Visible en la navegación** para esta página de práctica.
3. Pulsa **Enviar**. Abre la página nueva con la flecha de su fila. [Crear una página nueva](../pages/manage-pages.md#crear-una-página-nueva)

## 2. Construir la estructura en Navigator

1. Pulsa el botón para añadir un componente junto al nombre de la página. Busca **Header**, pulsa **+** y selecciónalo. Escribe **Plantas para cada espacio** y elige el nivel **H1**.
2. Con el botón junto al nombre de la página, añade un **Layout** debajo de Header. Con el botón junto a ese Layout, añade dentro dos Layouts. Ambos deben tener la misma sangría.
3. Añade los componentes de la tabla con el botón junto al Layout anidado correspondiente. Comprueba su orden en **Navigator**. [Anidar Layouts](../components/basic/layout.md#anidar-layouts-en-una-sección)

| Posición | Componente | Contenido o ajuste |
| --- | --- | --- |
| Primer Layout anidado | **Paragraph** | *¿Cuánto sol recibe tu jardín o balcón? Elige plantas para lugares soleados o descubre variedades que crecen bien en la sombra.* |
| Primer Layout, debajo del texto | **Button** | **Ver plantas de sol**, con un enlace a tu categoría de plantas de sol. |
| Segundo Layout anidado | **Image** | Con **Modificar imagen**, elige una foto de plantas en la sombra. [Image](../components/media/image.md) |
| Segundo Layout, debajo de la foto | **Button** | **Ver plantas de sombra**, con un enlace a tu categoría de plantas de sombra. |

**Consejo:** pon nombres reconocibles a los dos Layouts anidados, por ejemplo *Plantas de sol* y *Plantas de sombra*. Usa **Nombre de identificación** en la pestaña con el icono de engranaje. Así encontrarás el bloque correcto al ajustar su anchura.

## 3. Ajustar la disposición a cada pantalla

1. Elige la vista de escritorio arriba en el editor y selecciona el Layout exterior. Abre **Disposición**, elige **Flexbox** en **Tipo de disposición** y selecciona la dirección de fila en **Dirección flex**.
2. Selecciona el primer Layout anidado, abre **Disposición** y pon **Ancho de columna** en **8**. Pon el segundo en **4**. Para cambiar el ancho de toda la sección, selecciona el Layout exterior y usa **Tamaño**.
3. Configura los dos Layouts anidados como **Flexbox** en columna para que cada botón quede debajo de su texto o foto. En la vista de escritorio, comprueba que el texto ocupa más espacio que la foto.
4. Elige **Móvil**, selecciona de nuevo el Layout exterior y usa la flecha hacia abajo en **Dirección flex**. Revisa que el texto aparezca encima de la foto y que ambos bloques tengan espacio también en la vista de tableta. [Adaptar la disposición a móviles](../components/basic/layout.md#adaptar-la-disposición-a-móviles)



Para que un botón ocupe todo el ancho disponible en el móvil, selecciona **Button** en **Móvil** y activa **FullWidth**. Comprueba ambos botones en la vista previa móvil.

Para restablecer un ajuste en Móvil, usa el botón junto al ajuste. Móvil recupera el valor de Tableta si lo has definido allí, o el de Escritorio en caso contrario.

Si los dos bloques quedan demasiado juntos en **Móvil**, selecciona el Layout exterior, abre **Disposición** y ajusta la separación entre elementos. Comprueba el espacio en la vista previa móvil del CMS.

![El ajuste de separación en neerlandés muestra Desactivado, S, M, L y la opción personalizada.](../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

## 4. Destacar productos con ProductsDisplay

1. En **Navigator**, añade **ProductsDisplay** debajo del Layout exterior con el botón junto al nombre de la página. El Layout exterior y ProductsDisplay deben quedar al mismo nivel.
2. Selecciona **ProductsDisplay**. Pulsa el botón de selección de oferta en la vista previa del CMS. En la vista en neerlandés se llama **Aanbod**.
3. Elige la oferta y pulsa **Guardar la oferta en la vista de productos**. Comprueba en **QueryParams** que aparecen los filtros de tu oferta. [Elegir y guardar una oferta](../components/get-started/products-display.md#elegir-y-guardar-una-oferta)
4. Escribe **Plantas destacadas** como título. Pon **AantalPartijen** en **3**, elige **Cuadrícula** en las opciones de disposición y deja **Tamaño** en su valor predeterminado. Un lote es un grupo de productos del surtido de la tienda.

![El botón Aanbod abre el selector de ofertas en la vista previa del CMS en neerlandés.](../../assets/screenshots/components/products-display/offer-picker.nl.jpg)

## 5. Revisar y guardar

1. En la vista previa, pulsa ambos botones y comprueba que cada uno abre la categoría correcta.
2. Comprueba en escritorio y móvil que los productos aparecen debajo de los dos bloques y que las tarjetas se leen bien.
3. Pulsa **Guardar** (icono de disquete). Tu página de catálogo queda guardada como borrador en el CMS. [Guardar y publicar](../pages/save-publish.md)
