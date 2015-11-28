ember-intl uses the translation files, by default, to discover what CLDR data is required to pull into the application.  Since the translations are being pulled from what is assumed to be an API, it's important to inform ember-intl of what locales your application needs to support.

```js
// config/environment.js
module.exports = function(environment) {
  return {
    ENV: {
      // ...
      intl: {
        locales: ['en-us', 'es-es', 'fr-fr']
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

    return fetch('/api/translations/en').then((translations) => {
      intl.addTranslations('en', translations);
      intl.setLocale('en');
    });
  }
});
```