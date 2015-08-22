## Polyfill

Ember Intl automatically pushes the Intl.js polyfill to your assets folder.  This however is fully configurable.  From disabling entirely for the cases where applications only target modern Chrome and Firefox versions to cherry-picking locales (though, not usually necessary).
 
### Disabling
```js
// config/environment.js
module.exports = function() {
  return {
    intl: {
      disablePolyfill: true
    }
  };
};
```

### Cherry pick CLDR modules

At build time, we copy roughly 700 files, totaling 18mb, to the asset folder.  Don't worry, this does not add weight to your app or vendor files.  The only penalty you incur is at build time with the ember-cli build pipeline.  Since most applications have a list of locales they target, you can specify the locales in `config/environment.js` to optimize only copying the files needed.

```js
module.exports = function() {
  return {
    intl: {
      locales: ['en-us', 'fr-fr']
    }
  };
};
```

In this case, `en-us.js` and `fr-fr.js` will be copied to `/assets/intl/locales` on build.

### Change output path

```js
// ember-cli-build.js
var app = new EmberApp({
  outputPaths: {
    intl: '/assets/intl' // default
  }
});
```

## Polyfill.io

Intl.js polyfill was recently added to the [Polyfill service][], which is developed and maintained by a community of contributors led by a team at the [Financial Times](http://www.ft.com/). It is available thru `cdn.polyfill.io` domain, which routes traffic through [Fastly](http://www.fastly.com/), which makes it available with global high availability and superb performance no matter where your users are.

To use the Intl polyfill thru the [Polyfill service][] just add one script tag in your page before you load or parse your own JavaScript:

```
<script src="https://cdn.polyfill.io/v1/polyfill.min.js?features=Intl.~locale.en"></script>
```

When specifying the `features` to use thru the polyfill service, you have to specify what locale, or locales to load along with the Intl polyfill for the page to function, in the example above we are specifying `Intl.~locale.en`, which means only `en`, but you could do something like this:

```
<script src="https://cdn.polyfill.io/v1/polyfill.min.js?features=Intl.~locale.fr,Intl.~locale.pt"></script>
```

_note: the example above will load the polyfill with two locale data set, `fr` and `pt`._

This is by far the best option to use the Intl polyfill since it will only load the polyfill code and the corresponding locale data when it is really needed (e.g.: safari will get the code and patch the runtime while chrome will get an empty script tag).

[Polyfill service]: https://cdn.polyfill.io/v1/docs/