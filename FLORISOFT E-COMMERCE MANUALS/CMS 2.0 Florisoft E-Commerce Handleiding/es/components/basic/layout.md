# Layout

[Básico](README.md) · [Nederlands](../../../nl/components/basic/layout.md) · [English](../../../en/components/basic/layout.md) · [Deutsch](../../../de/components/basic/layout.md) · [Français](../../../fr/components/basic/layout.md)

**Layout** sirve para estructurar una página. Agrupa componentes, como una imagen junto a un texto, o aplica un fondo común a toda una sección. Puedes colocar varios Layouts dentro de otro. Cada bloque puede tener su propio contenido, anchura y disposición.

**Consejo: ¿quieres crear una página rápidamente?** Elige componentes de [Primeros pasos](../get-started/README.md) y añádelos directamente debajo de la página en Navigator. Con **Header**, **Paragraph** y **StockTiles** puedes crear una página de inicio sencilla sin Layout. [Sigue la guía de nivel 1](../../quickstart/level-1.md).

## Buscar el componente

Abre la página en el editor del CMS. En **Navigator**, a la derecha, pulsa el botón para añadir un componente junto a la página o al grupo. Busca **Layout** y pulsa **+** en la esquina inferior derecha de su tarjeta. [Añadir y ordenar componentes](../../editor/manage-components.md)

![Tarjeta de Layout en el selector. El botón para añadirlo está abajo a la derecha.](../../../assets/screenshots/components/layout/picker.en.jpg)

## Anidar Layouts en una sección

1. Añade un **Layout** para toda la sección. Será el Layout exterior.
2. En **Navigator**, pulsa el botón para añadir un componente junto a ese Layout. Añade otro **Layout** dentro.
3. Añade del mismo modo un segundo Layout anidado junto al primero. Comprueba que ambos tienen un nivel de sangría bajo el Layout exterior.
4. Pulsa el botón para añadir un componente en el primer Layout anidado y añade [Paragraph](../get-started/paragraph.md) para una explicación breve.
5. Añade [Image](../media/image.md) al segundo Layout anidado y elige una imagen. Si quieres un encabezado sobre el texto, añade [Header](../get-started/header.md).

![El Layout exterior contiene dos Layouts anidados. El primero contiene Paragraph y el segundo Image.](../../../assets/screenshots/components/layout/nested-layouts.en.jpg)

Usa el **Layout exterior** para ajustar cómo se colocan entre sí los Layouts anidados. Selecciona un **Layout anidado** para ajustar su anchura o distribuir su contenido.

**Consejo: pon nombres fáciles de reconocer a tus Layouts.** Elige **Escritorio** arriba, selecciona el Layout y abre la pestaña con el icono de engranaje. Escribe, por ejemplo, *Introducción* o *Foto de la colección* en **Nombre de identificación**. El nombre aparece junto al componente en **Navigator** y te ayuda a localizar rápidamente el Layout anidado que buscas.

## Elegir entre Flexbox y cuadrícula

Selecciona el Layout exterior en **Navigator** y abre **Disposición**. En **Tipo de disposición**, elige el icono de columnas para **Flexbox** o el icono de cuadrícula para **Cuadrícula**.

| Tipo | Cuándo usarlo |
| --- | --- |
| **Flexbox** | Para colocar elementos en una fila o columna. Por ejemplo, coloca texto junto a una imagen, o apila un encabezado, texto y un botón. |
| **Cuadrícula** | Para organizar bloques en filas y columnas. Por ejemplo, alinea tarjetas de categorías en un patrón regular. |

![En Layout type, el icono izquierdo selecciona Flexbox.](../../../assets/screenshots/components/layout/flex-type.en.jpg)
![En Layout type, el icono derecho selecciona Grid.](../../../assets/screenshots/components/layout/grid-type.en.jpg)

Usa **Distribución** para repartir los elementos en el espacio disponible y **Alineación** para alinear sus bordes o sus centros.

Elige la vista de escritorio, tableta o **Móvil** en la parte superior del editor. Abre **Disposición** y ajusta la separación entre elementos para ese tamaño de pantalla. Elige **Desactivado**, **S**, **M**, **L** o un valor personalizado. Para un valor personalizado, escribe, por ejemplo, `16px`. Despliega el campo para ajustar por separado los espacios entre filas y columnas. Comprueba el resultado en la vista previa del CMS.

![El ajuste de separación en neerlandés muestra Desactivado, S, M, L y la opción personalizada.](../../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

En **Flexbox**, usa **Dirección flex** para situar los elementos en fila o en columna. Con **Ajuste de línea**, elige si los elementos pasan a otra línea cuando falta espacio. En **Cuadrícula**, ajusta la alineación y la separación de la cuadrícula.

## Repartir la anchura entre Layouts anidados

1. Selecciona el primer Layout anidado en **Navigator**.
2. Abre **Disposición** y usa el control **Ancho de columna**, de **1** a **12**, para la pantalla elegida.
3. Selecciona el siguiente Layout anidado y ajusta su valor. Pon el mismo valor en los bloques que deben repartirse el espacio por igual. Dale un valor mayor al bloque que debe ocupar más de la misma fila.
4. Comprueba las proporciones en la vista previa. La separación y el ancho disponible de pantalla influyen en el espacio de cada bloque.

Las imágenes muestran **Kolombreedte**, el nombre de **Ancho de columna** en neerlandés.

![En Flexbox, el ancho de columna del primer Layout anidado está en 8.](../../../assets/screenshots/components/layout/column-width-flex.nl.jpg)
Para este ejemplo, usa **Flexbox** en fila. Pon **8** en el Layout anidado que contiene **Paragraph** y **4** en el que contiene **Image**. Así la explicación tiene más espacio. Para tres tarjetas iguales en **Cuadrícula**, usa las columnas **1–4**, **5–8** y **9–12**.

### Colocar un bloque en la cuadrícula

Selecciona un Layout anidado cuyo Layout exterior sea de tipo **Cuadrícula**. Abre **Disposición** y, en el ajuste de ancho, elige primero la columna inicial y después la final. Por ejemplo, selecciona las columnas **3** a **10** para centrar un bloque de ocho columnas. Cambia a **Tableta** o **Móvil** para ajustar la posición por separado. Comprueba el resultado en la vista previa del CMS.

![En el ajuste de ancho de columna en neerlandés están seleccionadas las columnas 3 a 10.](../../../assets/screenshots/components/layout/grid-column-range.nl.jpg)

Si el Layout exterior está directamente debajo de la página, elige **S**, **M** o **L** en **Tamaño**. Layout también ofrece **Desactivado**. Para repartir el espacio dentro de la sección, selecciona un Layout anidado y ajusta **Ancho de columna** en **Disposición**.

![El ajuste de tamaño del Layout exterior muestra Desactivado, S, M y L. Está seleccionado Desactivado.](../../../assets/screenshots/components/layout/direct-size.nl.jpg)

## Adaptar la disposición a móviles

1. Elige la vista de escritorio arriba en el editor y selecciona el Layout exterior.
2. Abre **Disposición** y usa, por ejemplo, **Flexbox** en fila para mostrar dos bloques uno al lado del otro.
3. Elige **Móvil** arriba en el editor y vuelve a abrir **Disposición** para el mismo componente.
4. En **Dirección flex**, pulsa la flecha hacia abajo para elegir la dirección de columna. En el móvil, los bloques quedan uno debajo del otro.
5. Revisa también la vista de tableta. Comprueba el orden, la anchura del texto y la separación en cada tamaño. Ajusta el ancho de columna del tamaño seleccionado si hace falta.

![En los ajustes para móviles, la flecha hacia abajo selecciona la dirección de columna.](../../../assets/screenshots/components/layout/mobile-direction.en.jpg)

Si has definido un valor en **Tableta** o **Móvil**, usa el botón de restablecer junto al ajuste para recuperar el valor heredado. **Tableta** toma el valor de **Escritorio**. **Móvil** toma el de **Tableta** si allí hay un valor propio, o el de **Escritorio** en caso contrario. También se aplica al relleno y a los márgenes.

Consulta también [Tamaños de pantalla y visibilidad](../../editor/device-visibility.md) y [Dar estilo a un componente](../../editor/component-styling.md).

**Consejo: usa un Layout como separador.** En una fila Flexbox o una cuadrícula, añade un Layout anidado vacío entre otros dos que tengan contenido. En **Ancho de columna**, asigna al separador, por ejemplo, **2** de las **12** unidades y **5** a cada uno de los otros bloques. Para añadir espacio vertical, usa el relleno dentro del componente o el margen fuera de él en la pestaña con el icono de paleta. Comprueba en la vista previa del CMS si la columna vacía sigue siendo útil en el móvil.

**Consejo: permite recorrer las columnas con el dedo en el móvil.** Coloca los Layouts dentro de un **Slider**, con un bloque por diapositiva. Configura, por ejemplo, **3** diapositivas visibles en escritorio y **1** en móvil. Así, los bloques aparecen en fila en el ordenador y se pueden recorrer deslizando el dedo en el móvil. [Colocar Layouts en un Slider](../navigation/slider.md#colocar-layouts-en-un-slider)

## Definir un enlace por idioma

1. Selecciona **Layout** en **Navigator** y abre el bloque de enlace.
2. Elige el idioma en **Editar traducciones**.
3. Introduce el destino en **Dirección del enlace**, en la columna del idioma. Repítelo para los demás idiomas que necesiten un destino diferente.
4. Abre la vista previa del CMS en cada idioma y pulsa el bloque para comprobar el enlace.

![La pantalla de traducciones muestra direcciones distintas para neerlandés y alemán.](../../../assets/screenshots/components/layout/translated-link.en.jpg)

## Añadir un color sobre el fondo

1. Selecciona el Layout y abre la pestaña de estilo con el icono de paleta.
2. En **Fondo**, abre **Propiedades de superposición** y elige un **Color de superposición**.
3. Ajusta la **Opacidad de superposición**. Con **0 %**, la capa es transparente. Con **100 %**, es opaca. Prueba con **45 %** y comprueba que el texto se sigue leyendo sobre la imagen.

![El control Overlay opacity está en el 45 %.](../../../assets/screenshots/components/layout/overlay-opacity.en.jpg)

## Configurar un vídeo de fondo

1. Abre **Medios** en los ajustes de **Layout**.
2. Usa **Modificar medios** para elegir un vídeo de la biblioteca multimedia o introduce la **URL del vídeo**.
3. Si hace falta y está disponible el ajuste, elige una **Imagen de vista previa**.
4. Comprueba en la vista previa del CMS que aparece el vídeo y que se lee el contenido del bloque.

![Los ajustes de medios de Layout en neerlandés muestran el botón para cambiar el archivo, el selector de posición y el campo Video URL.](../../../assets/screenshots/components/layout/background-video.nl.jpg)

## Colocar una imagen de fondo

Selecciona el **Layout** y abre **Multimedia** en la pestaña con los controles deslizantes. Elige una imagen con el botón para cambiar el archivo multimedia. En el selector de posición, pulsa o arrastra el punto a la posición deseada, o introduce **X %** e **Y %**. Comprueba en la vista previa del CMS qué parte de la imagen queda visible.

![El punto del selector de posición está a la derecha del centro.](../../../assets/screenshots/components/layout/background-position.nl.jpg)
