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
this.get('intl').t('product', {
  product: 'watch',
  price: 300
});
```

**formatMessage** _(translation, optionalOptions, optionalFormats)_


**formatHtmlMessage** _(value, optionalOptions, optionalFormats)_


**formatNumber** _(value, optionalOptions)_


**formatDate** _(value, optionalOptions)_


**formatTime** _(value, optionalOptions)_


**setLocale** _(localeName)_