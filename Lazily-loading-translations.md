## Writing Translations to `dist`

By default, translations stored in `<project root>` will be bundled into your application.  This is likely not optimal for many use-cases.  If you want more control over which translations are loaded and how they're loaded into your application, set `publicOnly` to `true`.

At build time, translations will be written to the `dist` output path instead of bundled inside of `app.js`.  For an example of how to load these translations at runtime, continue reading the section below.

```js
// config/environment.js
module.exports = function(environment) {
  return {
    ENV: {
      intl: {
        publicOnly: true
      }
    }
  }
};
```

## Asynchronous loading of translations

Manually configure ember-intl with the list of locales the application needs to support.  This is an important step, at build time we use this information to extract CLDR data.

```js
// config/environment.js
module.exports = function(environment) {
  return {
    ENV: {
      intl: {
        locales: ['en-us', 'en-ca', 'es-es', 'fr-fr']
      }
    }
  }
};
```

```js
// app/routes/application.js
export default Ember.Route.extend({
  intl: Ember.inject.service(),
  beforeModel() {
    const intl = this.get('intl');

    return fetch('/custom-api/translations/?loc[0]=en-ca&loc[1]=en-us').then((hash) => {
      return Ember.RSVP.all([
        intl.addTranslations('en-us', hash['en-ca']),
        intl.addTranslations('en-ca', hash['en-us'])
      ]).then(() => {
        // en-ca is primary, en-us is fallback
        intl.setLocale(['en-ca', 'en-us']);
      });
    });
  }
});
```