Manually configure ember-intl with the list of locales the application needs to support.  This is an important step, at build time we use this information to extract CLDR data.

```js
// config/environment.js
module.exports = function(environment) {
  return {
    ENV: {
      // ...
      intl: {
        locales: ['en-us', 'en-ca', 'es-es', 'fr-fr'],
        // use `publicOnly` if the translations will still be managed by ember-intl
        // but will not be bundled with the application.  If you are not
        // using `<project root>/translations` to store your translations, then setting `publicOnly`
        // is not necessary
        publicOnly: true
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