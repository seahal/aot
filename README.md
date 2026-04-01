# aot

`aot` is a Rails-oriented static publishing engine for applications that want static site generation and incremental revalidation, without turning Rails itself into the runtime renderer for the published site.

The intent is to treat Rails as the source of rendering concepts, especially Action View, while moving static artifact generation into a request-independent pipeline. The first major implementation direction is expected to reuse the minimal Action View rendering pieces needed to render templates offline.

This project is aimed at:

- SSG / build-time generation
- ISR-like on-demand incremental generation
- later revalidation and republishing flows

It is intentionally not aimed at:

- SSR
- CSR
- normal Rails request/response rendering inside `app/`

## Status

This repository is currently an early design-stage skeleton. It only establishes the initial package layout and documentation direction.

## Why `src/aot` exists in host apps

The long-term idea is for the host Rails app to keep runtime app code in `app/`, while placing static-generation sources outside that tree in something like `src/aot/`.

That separation keeps static publishing concerns distinct from SSR/CSR concerns and makes it clearer which code participates in artifact generation.

## Planned host app structure

Example:

```text
config/aot.rb
src/aot/
  routes/
  artifacts/
  publish/
  adapters/
```

## Planned gem structure

Example:

```text
lib/
  aot.rb
  aot/
    configuration.rb
    railtie.rb
    routing/
    rendering/
    artifacts/
    publishing/
    adapters/
    generators/
```

The gem is expected to stay focused on configuration, routing, rendering, artifact production, publishing, and adapter integration.

## Artifact directions

Future artifact types may include:

- HTML
- OGP images
- Chromium-rendered screenshots from HTML or SVG
- PDF
- sitemap files

Those are only directional notes for now. This repository does not implement them yet.

## Non-goals

- SSR
- CSR
- Rails `app/` runtime rendering for published static content
- feature-complete rendering pipeline work in this initial skeleton

## Current repository state

This is only the initial skeleton for the gem repository. No production behavior is implemented yet.
