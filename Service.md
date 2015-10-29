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

**t** _(value, options, formats)_

**formatMessage** _(value, options, formats)_

**formatHtmlMessage** _(value, options, formats)_

**formatNumber** _(value, options)_

**formatDate** _(value, options)_

**formatTime** _(value, options)_

**setLocale** _(localeName)_