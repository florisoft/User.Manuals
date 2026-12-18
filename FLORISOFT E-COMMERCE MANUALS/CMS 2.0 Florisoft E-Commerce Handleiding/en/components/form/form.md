# Form

[Form](README.md) · [Nederlands](../../../nl/components/form/form.md) · [Deutsch](../../../de/components/form/form.md) · [Français](../../../fr/components/form/form.md) · [Español](../../../es/components/form/form.md)

> [!IMPORTANT]
> Set up **Google reCAPTCHA** before publishing the form. This helps block most automated spam. [Create and enable Google reCAPTCHA](#create-and-enable-google-recaptcha)

Build a form with fields suited to your request. For example, ask for a subject and message in an information request.

## Where to find this component

Open the page in the CMS editor. In **Navigator** on the right, click the add-component button beside the page or group. Search for **Form**. See [Add and arrange components](../../editor/manage-components.md) if you need help finding the controls.

![Form component tile with its icon in the center and the add button in the lower right.](../../../assets/screenshots/components/form/picker.en.jpg)

The **Form** tile in the component picker. Click **+** in the lower right to add the component.

## How to use it

1. Add **Form** to the page.
2. Open the form and add the fields offered by its component picker.
3. Give each field a clear label and check which fields are required.
4. In a test environment, check that the submit button works and that the visitor receives confirmation.

If the form sits directly in a container, for example directly under the page, choose **S**, **M**, or **L** under **Size**.

Add a text field to the form when visitors need to enter a short value, such as a subject. The field then appears as **Text Input** under **Form** in Navigator.

![The Dutch Navigator shows Tekst Input under Formulier.](../../../assets/screenshots/components/form/text-input-navigator.nl.jpg)

## Create and enable Google reCAPTCHA

If **Form** shows a warning icon in **Navigator**, hover over it to read the message. Check whether **Use Recaptcha** is enabled on the form and whether reCAPTCHA is configured for the storefront. Follow the steps below.

![The Dutch Navigator shows a warning triangle next to Formulier.](../../../assets/screenshots/components/form/recaptcha-warning.nl.jpg)

Use reCAPTCHA v3 to protect the form from automated spam. Google assesses the submission in the background and assigns it a score.

### 1. Create the keys in Google

1. Sign in with a Google account that can manage the storefront’s reCAPTCHA project. Open the [reCAPTCHA registration page](https://www.google.com/recaptcha/admin/create).
2. Enter a recognizable name under **Label** and choose **Score based (v3)**.
3. Add the storefront domain under **Domains**, for example `example.com`. Enter the domain without a protocol or page path.
4. Select a Google Cloud project and submit the registration. If you have no project yet, create one first. [Create a Google Cloud project](https://console.cloud.google.com/projectcreate)
5. Note the **Site Key** and retrieve the **Secret Key**. If you manage the key in Google Cloud, open **Integration** on the key’s details page and select **Use legacy key**. [Google’s guide to reCAPTCHA keys](https://docs.cloud.google.com/recaptcha/docs/create-key-website#find_legacy_key)

### 2. Configure reCAPTCHA for the storefront

These settings are part of the storefront configuration. Open the storefront settings or ask your storefront administrator to configure them.

| Storefront setting | Value |
| --- | --- |
| **RECAPTCHAACTIEF** | Enabled |
| **RECAPTCHASITEKEY** | The Google **Site Key** |
| **RECAPTCHASECRETKEY** | The **Secret Key** from the same registration |

Save the settings and have the storefront restarted. Keep the **Secret Key** in the protected storefront settings. Keep it out of chats and screenshots.

### 3. Enable reCAPTCHA for the form

1. Select **Form** in **Navigator** and enable **Use Recaptcha**. If the option is disabled, check that reCAPTCHA is active in the storefront settings and that both keys have been entered.
2. Save the page and publish the change in the test environment. [Save and publish](../../pages/save-publish.md)
3. Open the form page on the test storefront using the registered domain. Submit the form with test data and check the confirmation. Then check form tracking in the CMS for the submission record. [Form tracking](../../settings/form-tracking.md)

## Example

![E-mail subject sets the subject for the practice form. The preview shows the Waar kunnen we mee helpen? field.](../../../assets/screenshots/components/form/example.en.png)

1. **E-mail subject** sets the subject for the practice form.
2. The preview shows the **Waar kunnen we mee helpen?** field.
