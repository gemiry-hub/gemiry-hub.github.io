# Legal pages

Per-app **Privacy Policy** and **Terms & Conditions** pages live here. They are
reachable by direct URL but are **not listed anywhere** on the public site, and
they carry a `noindex, nofollow` meta tag (and are disallowed in `robots.txt`)
so app names aren't surfaced by search engines.

## URL pattern

```
https://gemiry.com/legal/<app-slug>/privacy/
https://gemiry.com/legal/<app-slug>/terms/
```

The clean URL comes from the folder + `index.html`. Use these direct links in
each app's store listing and in-app "Privacy" / "Terms" links.

## Apps

| App | Slug | Privacy | Terms |
| --- | --- | --- | --- |
| Any Video Converter | `videoconverter` | ✅ | ✅ |
| Audio Converter | `audioconverter` | ✅ | ✅ |
| Authik | `authik` | ✅ | ✅ |
| Battery Info | `batteryinfo` | ✅ | — |
| Camera Viewer | `cameraviewer` | ✅ | — |
| Cleaner11 | `cleaner11` | ✅ | ✅ |
| Disk Info | `diskinfo` | ✅ | — |
| Disk Speed | `diskspeed` | ✅ | — |
| Duplicate Cleaner | `duplicatecleaner` | ✅ | ✅ |
| Keyboard Tester | `keyboardtester` | ✅ | — |
| FilmScan | `filmscan` | ✅ | — |
| MonitorSync | `monitorsync` | ✅ | ✅ |
| PasteShelf | `pasteshelf` | ✅ | — |
| Passport Photo Creator | `passportcreator` | ✅ | — |
| PDF Toys | `pdftoys` | ✅ | ✅ |
| ProPartition | `propartition` | ✅ | — |
| ProRecovery | `prorecovery` | ✅ | ✅ |
| ProRename | `prorename` | ✅ | — |
| ProRip | `prorip` | ✅ | ✅ |
| ProShred | `proshred` | ✅ | ✅ |
| Re:Sound | `resound` | ✅ | — |
| ReScreen | `rescreen` | ✅ | — |
| PDF Reader | `readd` | ✅ | — |
| Scann | `scann` | ✅ | ✅ |
| Snipik | `snipik` | ✅ | ✅ |
| StickNote | `sticknote` | ✅ | ✅ |
| Video Player | `videoplayer` | ✅ | ✅ |
| Volmix | `volmix` | ✅ | ✅ |
| Zipik | `zipik` | ✅ | ✅ |

Video Converter (Android) also has an **LGPL source** page,
`legal/videoconverter/source/`, that serves the FFmpeg and LAME source archive
for each released version (the app's notices link there). Add a row to its
Releases table and the archive beside it for each new version, and keep old
archives for as long as that version is distributed.

## Adding a new app

1. Copy the `_template` folder and rename it to your app's slug, e.g.:

   ```
   legal/_template/  ->  legal/mynewapp/
   ```

2. In both `privacy/index.html` and `terms/index.html`, replace the
   placeholders:
   - `[App Name]` — the app's display name
   - `[Month DD, YYYY]` — the "Last updated" date
   - `[one-line description ...]` — what the app does (intro of both pages)
   - `[... list the stores it ships on]` — platforms / stores (Privacy intro)
   - Edit the bracketed `[...]` notes to match what the app actually does
     (what stays on-device, permissions, which SDKs — Firebase / AdMob /
     none — purchases, ads, etc.). The Privacy template assumes the Gemiry
     default of "we collect nothing ourselves"; if an app ever does collect
     data directly, rewrite sections 1, 5 and 7 honestly. Fill in
     the app-specific Terms section (section 3) with the one thing the user
     must take responsibility for, remove any sections that don't apply,
     and renumber the headings.
   - Governing law is already written as worldwide / country of
     establishment with consumer-law carve-out — leave it as is.

3. Add the app to the **Apps** table above.

4. Commit and push. The page is live at the URL pattern above.

> Keep the `_template` folder as-is so it stays available for the next app.
