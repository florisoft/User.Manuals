# Nivel 1 · Plantas disponibles

[Guía de inicio](README.md) · [Nederlands](../../nl/quickstart/level-1.md) · [English](../../en/quickstart/level-1.md) · [Deutsch](../../de/quickstart/level-1.md) · [Français](../../fr/quickstart/level-1.md)

Crea una página de inicio sencilla para un vivero. Los visitantes leen en una frase qué cultivas y ven las existencias en tarjetas. Utiliza una tienda que ya tenga stock.

**Consejo:** puedes crear esta página de inicio sin Layout. Añade los componentes de [Primeros pasos](../components/get-started/README.md) directamente debajo de la página. En la vista previa aparecen uno debajo del otro, en el orden de Navigator.

## 1. Crear la página

1. En el menú de gestión de contenidos del CMS, abre **Páginas** y pulsa **+** encima de la lista.
2. Escribe *Plantas disponibles* en el campo del título y revisa la **URL**. Deja vacío **Seleccionar plantilla (opcional)** y sin marcar **Visible en la navegación** para esta página de práctica.
3. Pulsa **Enviar**. Abre la página nueva con la flecha de su fila. [Crear una página nueva](../pages/manage-pages.md#crear-una-página-nueva)

## 2. Añadir tres componentes

Un componente es un elemento de tu página, como un encabezado o un botón. Para añadirlos, usa **Navigator**, a la derecha.

1. Pulsa el botón para añadir un componente junto al nombre de la página.
2. Busca el componente y pulsa **+** en su tarjeta.
3. Selecciona el nuevo componente en Navigator y complétalo según la tabla. Repite el proceso con los tres componentes.

![Navigator está a la derecha. El número 1 señala el nombre de la página.](../../assets/screenshots/guides/navigator.nl.png)

| Orden | Componente | Contenido o ajuste |
| --- | --- | --- |
| 1 | **Header** | **Plantas disponibles**. Elige el nivel de encabezado **H1**. |
| 2 | **Paragraph** | *Cultivamos plantas de jardín. Consulta abajo las plantas disponibles.* Deja el número de columnas en **1**. |
| 3 | **StockTiles** | Abre sus ajustes y conserva el **Tamaño** predeterminado. Las tarjetas utilizan el stock disponible de la tienda. |

Adapta *plantas de jardín* a lo que cultivas si hace falta.

![El ajuste Size controla la anchura de StockTiles. En la vista previa aparecen las tarjetas debajo del encabezado.](../../assets/screenshots/components/stock-tiles/example.en.png)

## 3. Revisar y guardar

1. En la vista previa del CMS, confirma que las tarjetas están debajo del párrafo. Selecciona **Móvil** arriba en el editor y comprueba que son fáciles de leer y tocar.
2. Pulsa una tarjeta en la vista previa y comprueba que abre el surtido correspondiente. [StockTiles](../components/get-started/stock-tiles.md)
3. Pulsa **Guardar** (icono de disquete). La primera página de inicio queda guardada como borrador en el CMS. [Guardar y publicar](../pages/save-publish.md)

Si la tienda de práctica aún no tiene stock, usa un [Button](../components/navigation/button.md) con el texto **Ver plantas disponibles** y enlázalo a tu página de surtido existente.

## Ejercicio extra · Añadir el horario al pie de página

Puedes cambiar el horario en el CMS en un solo sitio para todas las páginas que usan el mismo pie. Pruébalo en el borrador del pie de página.

1. En el menú del CMS, abre la edición del pie y selecciona **Footer** en Navigator. Si falta, añádelo dentro del contenedor del pie. [Configurar el pie de página](../components/navigation/footer.md)
2. Abre el horario y escribe *Horario de apertura* en **Título**. Escribe *Lunes* a la izquierda y *09:00–16:00* a la derecha.
3. Comprueba que el horario aparece al final de la vista previa. Pulsa **Guardar** para conservar el borrador.
