If you want to customize the default settings, take a look at the `Settings.Jonnitto.yaml` file. If no node property is given, these default values will be taken. If you, for example, want to let the editor choose if the video is has the controls from the platform, you can activate the mixin in your file where you override node types like that:

```yaml
"Jonnitto.PrettyEmbedVideoPlatforms:Content.Video":
  superTypes:
    "Jonnitto.PrettyEmbedHelper:Mixin.Controls": true
```

These are the available mixins:

| Mixin name (Prefix: `Jonnitto.PrettyEmbed`) | Description                                                                 | Default value | Enabled per default | Video | Audio | YouTube/Vimeo | VideoStreaming |
| ------------------------------------------- | --------------------------------------------------------------------------- | :-----------: | :-----------------: | :---: | :---: | :-----------: | :------------: |
| `Helper:Mixin.Autoplay`                     | Enables autoplay                                                            |    `false`    |                     |   ✓   |       |               |       ✓        |
| `Helper:Mixin.BackendLabel`                 | Read the title of the video and set this as label in the content tree       |               |          ✓          |       |       |       ✓       |                |
| `Helper:Mixin.Controls`                     | Show the controls                                                           |    `true`     |                     |   ✓   |       |       ✓       |       ✓        |
| `Helper:Mixin.Groups`                       | Enables the inspector groups                                                |               |          ✓          |   ✓   |   ✓   |       ✓       |       ✓        |
| `Helper:Mixin.Image`                        | Add the preview image property                                              |               |          ✓          |   ✓   |       |       ✓       |       ✓        |
| `Helper:Mixin.Lightbox`                     | Open the video in a lightbox property                                       |    `false`    |          ✓          |   ✓   |       |       ✓       |       ✓        |
| `Helper:Mixin.Loop`                         | Loop the video                                                              |    `false`    |                     |   ✓   |   ✓   |       ✓       |                |
| `Helper:Mixin.Metadata`                     | Safe the metadata, e.g. duration and all the data from the oembed service.  |               |          ✓          |   ✓   |   ✓   |       ✓       |                |
| `Helper:Mixin.Muted`                        | Mutes the player                                                            |    `false`    |                     |   ✓   |       |       ✓       |       ✓        |
| `Helper:Mixin.PreserveAspectRatio`          | If the lightbox is active, the preview image can preserve his aspect ratio. |    `true`     |          ✓          |       |       |       ✓       |                |
| `Helper:Mixin.Title`                        | Pass the title as `aria-label` to the component.                            |    `true`     |          ✓          |       |       |               |                |
| `Audio:Mixin.Assets`                        | Set assets (internal) for the audio player                                  |               |          ✓          |       |   ✓   |               |                |
| `Audio:Mixin.ExternalSources`               | Set external sources for the audio player                                   |               |          ✓          |       |   ✓   |               |                |
| `Audio:Mixin.Sources`                       | Combine internal and external sources for the audio player                  |               |          ✓          |       |   ✓   |               |                |
| `Video:Mixin.Assets`                        | Set assets (internal) for the video player                                  |               |          ✓          |   ✓   |       |               |                |
| `Video:Mixin.ExternalSources`               | Set external sources for the video player                                   |               |          ✓          |   ✓   |       |               |                |
| `Video:Mixin.Sources`                       | Combine internal and external sources for the video player                  |               |          ✓          |   ✓   |       |               |                |
| `Video:Mixin.Tracks`                        | Enable setting of subtitles and captions                                    |               |          ✓          |   ✓   |       |               |                |
| `VideoPlatforms:Mixin.VideoID`              | Let the user enter the video ID or the URL                                  |               |          ✓          |       |       |       ✓       |                |
