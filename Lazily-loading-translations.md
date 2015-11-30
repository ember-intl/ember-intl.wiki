Manually configure ember-intl with the list of locales the application needs to support.  This is an important step, at build time we use this information to extract CLDR data.

```js
// config/environment.js
module.exports = function(environment) {
  return {
    ENV: {
      // ...
      intl: {
        locales: ['en-us', 'es-es', 'fr-fr']
      }
      // ...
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

    return fetch('/custom-api/translations/?loc[0]=en-ca&loc[1]=en-us').then((translations) => {
      Ember.RSVP.all([
        intl.addTranslations('en-us', translations['en-ca']),
        intl.addTranslations('en-ca', translations['en-us'])
      ]).then(() => {
        // en-ca is primary, en-us is the fallback
        intl.setLocale(['en-ca', 'en-us']);
      });
    });
  }
});
```