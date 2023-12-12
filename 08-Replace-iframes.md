If you want to parse existing content with iframes and replace them automatically, you can add `Jonnitto.PrettyEmbed:ReplaceIframes` with an `@process` like that:

```elm
@process.replaceIframes = Jonnitto.PrettyEmbed:ReplaceIframes
```

The `content` property is per default set to `${value}`.