## Handlebars

```Handlebars
<h2 id="title">{{t 'hello'}}</h2>
```

## Handlebars / html attributes

```Handlebars
<input type='email' value='Some value' placeholder={{t 'auth.email'}}>
```

## Handlebars / component params

```Handlebars
{{input value=email placeholder=(t 'auth.email')}}
```

## Using in components / services, etc

```javascript
intl: Ember.inject.service(),
var title = this.get('intl').findTranslationByKey('shared.confirmMessage');
```