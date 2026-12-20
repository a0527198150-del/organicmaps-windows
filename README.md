# Organic Maps for Windows

This repository holds only a GitHub Actions workflow that builds the Windows
desktop version of [Organic Maps](https://organicmaps.app) from the official
source (github.com/organicmaps/organicmaps), following the project's own
Windows CI steps. The result is an unsigned, portable folder uploaded as the
`OrganicMaps-Windows` artifact of each run.

Organic Maps is licensed under Apache-2.0; see the upstream repository.

## Patches

`patches/` holds changes applied on top of the upstream source before the build:

- `01-modern-ui.patch`: a consumer-style desktop UI. Floating search box with a results
  dropdown, floating map buttons (layers, zoom, my position, menu), a light theme,
  a right-click menu for directions and bookmarks, a one-click map download card,
  a cleaner place page and map downloader, and missing Hebrew translations.
  The developer toolbar is still there when Developer mode is on in Settings.
