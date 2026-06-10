# pilot-prep-figures

Public-domain FAA Airman Knowledge Testing Supplement (AKTS / CT-8080-series)
figures, extracted as PNGs and served via [jsDelivr](https://www.jsdelivr.com/)
to the [pilot-prep-mobile](https://github.com/smragan53-art/pilot-prep-pass) app.

## Sources

- `par/` — Private/Sport/Recreational Pilot AKTS (formerly CT-8080-2H)
- `ira/` — Instrument Rating AKTS (formerly CT-8080-3F)

All content is public-domain US Government work (FAA).

## Usage

Each figure is reachable at:

```
https://cdn.jsdelivr.net/gh/smragan53-art/pilot-prep-figures@main/<exam>/<exam>-fig-<N>.png
```

For example:

```
https://cdn.jsdelivr.net/gh/smragan53-art/pilot-prep-figures@main/par/par-fig-12.png
https://cdn.jsdelivr.net/gh/smragan53-art/pilot-prep-figures@main/ira/ira-fig-47.png
```

The pilot-prep-mobile app's `data/figureRegistry.tsx` builds these URLs
automatically from a base + figure ref.
