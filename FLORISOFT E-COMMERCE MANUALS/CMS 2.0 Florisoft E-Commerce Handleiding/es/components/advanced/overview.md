# Overview

[Avanzado](README.md) · [Nederlands](../../../nl/components/advanced/overview.md) · [English](../../../en/components/advanced/overview.md) · [Deutsch](../../../de/components/advanced/overview.md) · [Français](../../../fr/components/advanced/overview.md)

Usa **Overview** para mostrar como tarjetas las subpáginas de una o varias páginas del CMS. Por ejemplo, crea una página de inspiración con una tarjeta por tema.

## Añadir Overview

Abre la página en el editor del CMS. En **Navigator**, pulsa el botón para añadir un componente junto a la página o al grupo. Selecciona **Overview** en la categoría avanzada.

![La tarjeta de Overview tiene un icono de cuatro cuadrados y un botón más en la esquina inferior derecha.](../../../assets/screenshots/components/overview/picker.nl.jpg)

## Elegir las tarjetas que se muestran

Crea la plantilla de tarjeta antes de vincularla. Añade un **Layout**, coloca dentro un **Header** y abre la pestaña con el icono de engranaje en cada componente. En **Tag**, asigna **Link** al Layout y **Title** al Header. Guarda la plantilla. Cada tarjeta toma así el título y el enlace de su subpágina.

1. Crea las subpáginas en la lista de páginas del CMS con el botón para añadir subpáginas junto a la página principal.
2. Empieza en **Escritorio**. Selecciona **Overview** y elige una o varias páginas principales cuyas subpáginas quieras mostrar.
3. En **TemplateId**, elige la plantilla de las tarjetas. Ajusta el máximo de elementos, los elementos por fila, la paginación y la separación.
4. Cambia a **Tableta** y **Móvil** para ajustar esas opciones a cada pantalla. La selección de páginas principales se aplica a todos los dispositivos.
5. Activa la paginación si quieres que los visitantes recorran varias páginas de tarjetas. Para la separación, elige un valor predefinido o escribe uno personalizado.
6. Comprueba la disposición y el contenido de las tarjetas en la vista previa del CMS en ordenador y móvil. En el modo de edición, las tarjetas no abren las subpáginas.
7. Una vez publicadas la página de resumen y sus subpáginas, abre el resumen en la tienda. Pulsa las tarjetas para comprobar que abren las subpáginas correctas.

La página que contiene **Overview** queda excluida de su propia lista de tarjetas.

![En la vista de escritorio, los ajustes de Overview en neerlandés muestran la página principal, la plantilla de tarjeta, los elementos por fila, la paginación y la separación.](../../../assets/screenshots/components/overview/settings-responsive.nl.jpg)

![Dos tarjetas de Overview en una fila con los títulos Planten voor schaduw y Planten voor zon.](../../../assets/screenshots/components/overview/cards-preview.nl.jpg)

La plantilla toma el título de cada tarjeta de los ajustes de su subpágina.

[Crear y gestionar una página](../../pages/manage-pages.md) · [Añadir un enlace a la imagen de una tarjeta](../../editor/page-tags.md#añadir-un-enlace-a-la-imagen-de-una-tarjeta)

## Omitir subpáginas

Selecciona **Overview** y abre la pestaña del engranaje. En **PageOffset**, indica cuántas subpáginas quieres omitir al inicio. Con **1**, el listado empieza por la segunda subpágina. Con **0**, empieza por la primera. El ajuste se aplica antes de la paginación. Comprueba qué tarjeta aparece primero en la vista previa del CMS.

![El campo PageOffset en la pestaña del engranaje.](../../../assets/screenshots/components/overview/page-offset.nl.jpg)
