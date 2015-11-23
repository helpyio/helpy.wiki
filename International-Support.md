Helpy supports internationalization, and includes translation files for some locales already.  If there is not one for your locale yet, please consider creating the `.yml` file and contributing it.

## Supported Locales

Current i18n support includes:

* English
* French
* Estonian
* Chinese
* Japanese
* Catalan

Coming soon:

* Russian

## How to contribute a locale

You should start by looking at the `en.yml` file and getting an understanding for the different keys and translatable elements.  Next create a copy of this file for your new locale, and replace all of the English values with your own language.  For example, if you wanted to create a spanish locale, you would name the file `es.yml`.  Also make sure the top key matches the file name.

Once you have the translation file written, add it to a Gist and submit a ticket requesting inclusion.

## Using Helpy internationally

To force Helpy to run in your locale, you will need to make sure you edit the `config/environments/production.rb` file and add/change the default i18n config to your preferred locale code:

`config.i18n.default_locale = :en`
