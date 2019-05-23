This tutorial gives insight on the use of the Path Configurator and explains the main GUI's.
To start you need some prerequisites.

### Prerequisites:
* installed Path Configurator ([Installation Tutorial](https://github.com/zhaw-gautsste/path-configurator/wiki/Installation-of-the-Path-Configurator))
* or use a Heroku hosted version of the Path Configurator


### Purpose of the application
Until now the GUI-Model of an application using the Path-Framework had to be manually modified in a text-editor. This application allows the visual configuration of the GUI-Model. The application itself is also created with the Path-Framework.


### Main Menu
The Main Menu has three sections. The first section is for adding new Pages or Forms. This is were most of the work will be done. The second section is for exporting the GUI-Model and Translation Files.
The third section provides an overview of all available colors and all the already added Icons.


### Pages & Elements
On the `Pages` page you can add new pages. There is also a list of all already added pages.
If you open a specific page you can edit it and add page elements on it. You can select the desired element on the `Add new Element` page. 
You have also the possibilty to show the `Preview Page` of the current page with all the added page elements. If the preview doesn't reflect the recent changes, try go back, open it again.


### Forms & Fields
On the `Forms` page you can add new forms. There is also a list of all already added forms.
If you open a specific form you can edit it and add form fields on it. You can select the desired field on the `Add new Element` page. 
You have also the possibilty to show the `Preview Form` of the current form with all the added form fields.
If the preview doesn't reflect the recent changes, try go back, open it again.
Please note that the default form field buttons like delete, ok and cancel are always shown. They are defined static and not yet dynamically loaded.

### Export
If the exported file doesn't reflect the recent changes, try go back, open the page again and download again. The GUI-Model file can be copied into the GUI-Model of an empty Path-Application. The empty example for the Path-Configurator can be found [here](https://github.com/zhaw-gautsste/path-configurator-example). It is based on the existing [Path-Example-App](https://github.com/zhaw-gautsste/path-example).

The translations of the Translation file have to be copied manually into the `translation-service.ts` file. English is used as default language and currently there is support for German, Italian and French. Basically you could add any language you want instead of the already specified. It is just not implemented in the Path Configurator yet.