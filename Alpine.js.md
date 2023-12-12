This package uses [Alpine.js](https://alpinejs.dev) under the hood. It includes a small check, if the variable `Alpine` is available and if not, it will download it. If you also use [Alpine.js], please make your instance globally available width `window.Alpine = Alpine`. To disable this check set `includeAlpineJsCheck` in your Settings.yaml to `false`:

```yaml
Jonnitto:
  PrettyEmbed:
    includeAlpineJsCheck: false
```

# Events and methods for the player

## Stop or reset player

You can eihter fire an event called `prettyembedPause` or `prettyembedReset` to pause or reset all players. In Alpine.js context, you can call `$dispatch('prettyembedPause')` for example. Otherwise you can call `window.dispatchEvent(new Event('prettyembedPause'))`

If you want to have a more control you can use the custom magic `$prettyembedPause` or `$prettyembedReset`.

You can pass one argument to these functions. This can be a CSS-selector or an element: `$prettyembedPause('section')` / `$prettyembedPause(document.body)` If you pass no argument (`$prettyembedPause` or `$prettyembedPause()`) `document` will be use as root element

You can also use following shortcuts: `Audio`, `Video`, `Vimeo` or `YouTube`. These are case-insensitive. `$prettyembedPause('YouTube')`

Examples:

- Pause / Reset all player `$prettyembedPause` / `$prettyembedReset`
- Pause / Reset all videos in area with CSS-selector: `$prettyembedPause('.first,.second')` / `$prettyembedReset('.first,.second')`
- Pause / Reset all Vimeo player `$prettyembedPause('Vimeo')` / `$prettyembedReset('Vimeo')` _You could also write `'.jonnitto-prettyembed--vimeo'` as the selector, but we use the shortcut_

## Events

On every `play`, `pause` or `finished` an event with the name `prettyembed` will be fired with some details. These events are not fired on video with autoplay when the user didn't made any interaction

```js
document.addEventListener("prettyembed", (event) => {
  console.log(event.detail);
});
```