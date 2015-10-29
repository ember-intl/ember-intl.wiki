ember-intl ships with a service which exposes an API to programmatically interface with all the known functionality exposed through the declarative helpers.

## How to inject service

```js
export default Ember.Component.extend({
  intl: Ember.inject.service()
});
```
## Properties

**locale** _readOnly_

The current locale associated with the application.  To set this property, use the `setLocale` method.

## Methods

**t** _(translationKey, optionalOptions, optionalFormats)_

Unlike `formatMessage`, the `t` method accepts a translation key instead of a translation string.  This method returns a translated string.  To provide values to the dynamic segment of the translation, pass an object hash.

```yaml
product: '{name} will cost {price, number, USD}'
```

```js
// Formats are typically defined in `app/format.js` and will be used if
// the format object is omitted. However, this example covers the most
// complex use of the method and explicitly passes a formats hash
const formats = {
  number: {
    USD: { style: 'currency', currency: 'USD' },
    currency: {
      style: 'currency',
      minimumFractionDigits: 2
    }
  }
};

this.get('intl').t('product', {
  product: 'watch',
  price: 300
}, formats);
```

**formatMessage** _(translation, optionalOptions, optionalFormats)_

`formatMessage` formats a translation string. Unlike the `t` method, it accepts a translation string instead of a translation key.

```js
this.get('intl').formatMessage('{name} will cost {price, number, USD}', {
  product: 'watch',
  price: 300
});
```

**formatHtmlMessage** _(value, optionalOptions, optionalFormats)_

Documentation missing

**formatNumber** _(value, optionalOptions)_

Documentation missing

**formatDate** _(value, optionalOptions)_

Documentation missing

**formatTime** _(value, optionalOptions)_

Documentation missing

**setLocale** _(localeName)_

Documentation missing

**exists** _(translationKey)_

Documentation missing

**addTranslation** _(locale, key, value)_

Documentation missing

**addTranslations** _(locale, hahs)_

Documentation missing

**findTranslationByKey** _(translationKey, optionalLocale)_

Documentation missing