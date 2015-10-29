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
// Formats are typically defined in app/format.js and will be used if
// you omit a formats object. However, you have the ability to
// explicitly pass a format hash, so this example includes the most
// complex use of `t`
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


**formatHtmlMessage** _(value, optionalOptions, optionalFormats)_


**formatNumber** _(value, optionalOptions)_


**formatDate** _(value, optionalOptions)_


**formatTime** _(value, optionalOptions)_


**setLocale** _(localeName)_