# SealSkin Apps Registry

A [SealSkin](https://docs.linuxserver.io/selkies/components/sealskin-apps) app registry for custom Selkies apps.

## Contents

- `apps.yml` - app manifest consumed by SealSkin
- `autostart/` - per-app X11 and Wayland autostart scripts

## Apps

- **Hype** - Markdown presentation app ([docker-hype](https://github.com/littlebitstudios/docker-hype))
- **Ladybird** - Ladybird browser ([docker-ladybird](https://github.com/littlebitstudios/docker-ladybird))

## Usage

Add the raw `apps.yml` URL as a custom store in the SealSkin admin UI:

```text
https://raw.githubusercontent.com/jaherron/sealskin-apps/main/apps.yml
```

For ngit/GitHub hosting, use the appropriate raw URL for your preferred mirror.
