# Formulair

[Formulair](README.md) · [Nederlands](../../../nl/components/form/form.md) · [English](../../../en/components/form/form.md) · [Deutsch](../../../de/components/form/form.md) · [Español](../../../es/components/form/form.md)

> [!IMPORTANT]
> Configurez **Google reCAPTCHA** avant de publier le formulaire. Vous aiderez ainsi à bloquer la plupart des envois indésirables automatisés. [Créer et activer Google reCAPTCHA](#créer-et-activer-google-recaptcha)

Créez un formulaire avec les champs adaptés à votre besoin, par exemple un objet et un message pour une demande d’informations. Dans le sélecteur français, le composant **Form** s’appelle **Formulair**.

## Trouver le composant

Ouvrez la page dans l’éditeur du CMS. Dans le **Navigator**, à droite, cliquez sur le bouton d’ajout de composant à côté de la page ou du groupe. Recherchez **Formulair** et cliquez sur **+** en bas à droite de sa vignette. [Ajouter et organiser des composants](../../editor/manage-components.md)

![Vignette Formulair dans le sélecteur. Le bouton d’ajout se trouve en bas à droite.](../../../assets/screenshots/components/form/picker.en.jpg)

## Régler le formulaire

1. Ajoutez **Formulair** à la page.
2. Ouvrez le formulaire dans l’éditeur et ajoutez les champs proposés par son sélecteur de composants.
3. Donnez un libellé clair à chaque champ. Vérifiez lesquels sont obligatoires.
4. Dans un environnement de test, vérifiez que l’envoi fonctionne et que le visiteur reçoit une confirmation.

Si le formulaire se trouve directement dans un conteneur, par exemple sous la page, choisissez la taille **S**, **M** ou **L**.

Ajoutez un champ de texte au formulaire pour permettre aux visiteurs de saisir un texte court, par exemple un objet. Le champ apparaît ensuite sous le nom **Saisie de texte** dans le Navigator.

![Le Navigator néerlandais affiche Tekst Input sous Formulier.](../../../assets/screenshots/components/form/text-input-navigator.nl.jpg)

## Créer et activer Google reCAPTCHA

Si une icône d’avertissement apparaît à côté de **Formulair** dans le **Navigator**, survolez-la pour lire le message. Vérifiez que reCAPTCHA est activé pour le formulaire et configuré pour la boutique. Suivez les étapes ci-dessous.

Utilisez reCAPTCHA v3 pour protéger le formulaire du spam automatisé. Google évalue l’envoi en arrière-plan et lui attribue un score.

![Un triangle d’avertissement apparaît à côté de Formulier dans le Navigator néerlandais.](../../../assets/screenshots/components/form/recaptcha-warning.nl.jpg)

### 1. Créer les clés dans Google

1. Connectez-vous avec un compte Google autorisé à gérer le projet reCAPTCHA de la boutique. Ouvrez [l’inscription à reCAPTCHA](https://www.google.com/recaptcha/admin/create).
2. Saisissez un nom reconnaissable dans le champ du libellé (**Label** en anglais) et choisissez le mode basé sur un score (**Score based (v3)**).
3. Dans les domaines (**Domains**), ajoutez le domaine de la boutique, par exemple `example.com`. Saisissez le domaine sans protocole ni chemin.
4. Choisissez un projet Google Cloud et envoyez l’inscription. Si vous n’avez pas de projet, créez-en un. [Créer un projet Google Cloud](https://console.cloud.google.com/projectcreate)
5. Notez la clé du site (**Site Key**) et récupérez la clé secrète (**Secret Key**). Si vous gérez la clé dans Google Cloud, ouvrez **Integration** sur la fiche de la clé et choisissez **Use legacy key** dans l’interface anglaise. [Documentation Google sur les clés reCAPTCHA](https://docs.cloud.google.com/recaptcha/docs/create-key-website#find_legacy_key)

### 2. Régler reCAPTCHA dans la configuration de la boutique

Ouvrez les paramètres de la boutique ou demandez à l’administrateur de la boutique d’effectuer cette configuration.

| Paramètre de la boutique | Valeur |
| --- | --- |
| **RECAPTCHAACTIEF** | Activé |
| **RECAPTCHASITEKEY** | La **Site Key** de Google |
| **RECAPTCHASECRETKEY** | La **Secret Key** de la même inscription |

Enregistrez et faites redémarrer la boutique. Conservez la clé secrète dans les paramètres protégés de la boutique. Évitez de l’inclure dans les conversations ou les captures d’écran.

### 3. Activer reCAPTCHA pour le formulaire dans le CMS

1. Sélectionnez **Formulair** dans le **Navigator** et activez **Utiliser Recaptcha**. Si l’option est indisponible, contrôlez que reCAPTCHA est actif dans les paramètres de la boutique et que les deux clés sont renseignées.
2. Enregistrez la page et publiez la modification dans l’environnement de test. [Enregistrer et publier](../../pages/save-publish.md)
3. Ouvrez la page du formulaire dans la boutique de test sur le domaine enregistré. Envoyez le formulaire avec des données de test et vérifiez la confirmation. Consultez ensuite le suivi des formulaires dans le CMS pour vérifier l’enregistrement de l’envoi. [Suivi des formulaires](../../settings/form-tracking.md)

## Exemple

![E-mail subject fixe l’objet du formulaire d’exercice. L’aperçu affiche le champ « Waar kunnen we mee helpen? ».](../../../assets/screenshots/components/form/example.en.png)
