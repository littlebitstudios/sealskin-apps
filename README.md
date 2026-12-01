# SealSkin Apps Registry

A [SealSkin](https://docs.linuxserver.io/selkies/components/sealskin-apps) app registry for custom Selkies apps.

## Contents

- `apps.yml` - app manifest consumed by SealSkin
- `autostart/` - per-app X11 and Wayland autostart scripts

## Apps

- **Hype** - Markdown presentation app ([docker-hype](https://github.com/littlebitstudios/docker-hype))
- **Ladybird** - Ladybird browser ([docker-ladybird](https://github.com/littlebitstudios/docker-ladybird))
- **DENOS** - Nostr signer ([docker-denos](https://github.com/littlebitstudios/docker-denos))

## Usage

Add the raw `apps.yml` URL as a custom store in the SealSkin admin UI:

```text
https://raw.githubusercontent.com/littlebitstudios/sealskin-apps/main/apps.yml
```

`provider_config.port` is the container's **plain HTTP** Selkies port, `3000`. The images also expose `3001` for direct HTTPS access outside SealSkin, but SealSkin's readiness check uses HTTP, so pointing it at `3001` leaves launches stuck at "waiting for the desktop to respond".
