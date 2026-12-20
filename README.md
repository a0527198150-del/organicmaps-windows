# Organic Maps for Windows

This repository holds only a GitHub Actions workflow that builds the Windows
desktop version of [Organic Maps](https://organicmaps.app) from the official
source (github.com/organicmaps/organicmaps), following the project's own
Windows CI steps. The result is an unsigned, portable folder uploaded as the
`OrganicMaps-Windows` artifact of each run.

Organic Maps is licensed under Apache-2.0; see the upstream repository.

## Patches

`patches/` holds changes applied on top of the upstream source before the build:

- `01-modern-ui.patch`: a consumer-style desktop UI, used when Developer mode is off:
  a branded first-run card, a floating search box with keyboard navigation and a results
  dropdown, a floating route card (car / walk / bike, time and distance, or why there is
  no route with a download button), the place page as a floating card with Save and Share,
  toasts, floating map buttons, light and dark themes that follow night mode, a right-click
  menu for directions and bookmarks, a one-click map download card, and redesigned
  "Download maps", "My places", Settings and About windows, plus missing Hebrew translations.
  The developer toolbar is still there when Developer mode is on in Settings.
