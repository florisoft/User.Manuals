# Formulario

[Formulario](README.md) · [Nederlands](../../../nl/components/form/form.md) · [English](../../../en/components/form/form.md) · [Deutsch](../../../de/components/form/form.md) · [Français](../../../fr/components/form/form.md)

> [!IMPORTANT]
> Configura **Google reCAPTCHA** antes de publicar el formulario. Así ayudarás a bloquear la mayoría de los envíos de spam automatizados. [Crear y activar Google reCAPTCHA](#crear-y-activar-google-recaptcha)

Crea un formulario con los campos que necesites. Por ejemplo, pide un asunto y un mensaje para una solicitud de información.

## Buscar el componente

Abre la página en el editor del CMS. En **Navigator**, a la derecha, pulsa el botón para añadir un componente junto a la página o al grupo. Busca **Formulario** y pulsa **+** en la esquina inferior derecha de su tarjeta. [Añadir y ordenar componentes](../../editor/manage-components.md)

![Tarjeta de Formulario en el selector. El botón para añadirlo está abajo a la derecha.](../../../assets/screenshots/components/form/picker.en.jpg)

## Configurar el formulario

1. Añade **Formulario** a la página.
2. Abre el formulario en el editor y añade los campos que ofrece su selector de componentes.
3. Escribe una etiqueta clara para cada campo y comprueba cuáles son obligatorios.
4. En un entorno de prueba, comprueba que se puede enviar y que el visitante recibe una confirmación.

Si el formulario está directamente dentro de un contenedor, por ejemplo, debajo de la página, elige el tamaño **S**, **M** o **L**.

Añade un campo de texto al formulario para que los visitantes puedan introducir un texto breve, por ejemplo, el asunto. El campo aparece como **Campo de texto** debajo del formulario en Navigator.

![En el Navigator neerlandés aparece Tekst Input debajo de Formulier.](../../../assets/screenshots/components/form/text-input-navigator.nl.jpg)

## Crear y activar Google reCAPTCHA

Si ves un icono de advertencia junto a **Formulario** en **Navigator**, pasa el puntero por encima para leer el aviso. Comprueba que reCAPTCHA esté activado para el formulario y configurado para la tienda. Sigue los pasos de abajo.

Usa reCAPTCHA v3 para proteger el formulario del spam automatizado. Google evalúa el envío en segundo plano y le asigna una puntuación.

![En el Navigator neerlandés hay un triángulo de advertencia junto a Formulier.](../../../assets/screenshots/components/form/recaptcha-warning.nl.jpg)

### 1. Crear las claves en Google

1. Inicia sesión con una cuenta de Google que pueda gestionar el proyecto de reCAPTCHA de la tienda. Abre el [registro de reCAPTCHA](https://www.google.com/recaptcha/admin/create).
2. Escribe un nombre reconocible en la etiqueta (**Label** en inglés) y elige la opción basada en puntuación (**Score based (v3)**).
3. En los dominios (**Domains**), añade el dominio de la tienda, por ejemplo `example.com`. Introdúcelo sin protocolo ni ruta.
4. Selecciona un proyecto de Google Cloud y envía el registro. Si aún no tienes un proyecto, crea uno. [Crear un proyecto de Google Cloud](https://console.cloud.google.com/projectcreate)
5. Anota la clave del sitio (**Site Key**) y recupera la clave secreta (**Secret Key**). Si gestionas la clave en Google Cloud, abre **Integration** en los detalles de la clave y selecciona **Use legacy key** en la interfaz inglesa. [Guía de Google sobre claves de reCAPTCHA](https://docs.cloud.google.com/recaptcha/docs/create-key-website#find_legacy_key)

### 2. Ajustar reCAPTCHA en la configuración de la tienda

Abre la configuración de la tienda o pide a quien la administra que configure estas opciones.

| Ajuste de la tienda | Valor |
| --- | --- |
| **RECAPTCHAACTIEF** | Activado |
| **RECAPTCHASITEKEY** | La **Site Key** de Google |
| **RECAPTCHASECRETKEY** | La **Secret Key** del mismo registro |

Guarda los ajustes y pide que reinicien la tienda. Mantén la clave secreta en la configuración protegida de la tienda. Evita incluirla en conversaciones o capturas de pantalla.

### 3. Activar reCAPTCHA para el formulario en el CMS

1. Selecciona **Formulario** en **Navigator** y activa **Utilizar reCAPTCHA**. Si la opción no está disponible, comprueba que reCAPTCHA está activo en la configuración de la tienda y que las dos claves están introducidas.
2. Guarda la página y publica el cambio en el entorno de prueba. [Guardar y publicar](../../pages/save-publish.md)
3. Abre la página del formulario en la tienda de prueba en el dominio registrado. Envía el formulario con datos de prueba y revisa la confirmación. Después, comprueba el registro del envío en el seguimiento de formularios del CMS. [Seguimiento de formularios](../../settings/form-tracking.md)

## Ejemplo

![E-mail subject fija el asunto del formulario de práctica. La vista previa muestra el campo «Waar kunnen we mee helpen?».](../../../assets/screenshots/components/form/example.en.png)
