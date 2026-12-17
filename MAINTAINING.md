# Maintaining the COMInterface reference

GitHub Pages serves the root of `main` at https://sciospec.github.io/cominterface/.

| File | Purpose |
| --- | --- |
| `index.html`, `styles.css`, `assets/sciospec-logo.png` | Page structure, styling and logo |
| `app.js` | Release selector, device catalog and reference rendering |
| `api-data.js` | Versioned commands, parameters, examples, byte annotations and public changelog data |
| `CHANGELOG.md` | Public release history for repository readers |
| `Sciospec_COMInterface_Offline.html` | Self-contained copy of the same portal |
| `.nojekyll` | Serves the static files directly |

`API_RELEASES` maps each release to its device-family references. Share a reference across versions where the published protocol is identical. Register device families in the catalog in `app.js`; a family without a dataset for the selected release has no reference in that view.

Regenerate the offline copy and GitHub Pages archive together after changing the site files. The documentation packaging step advances the build number and stamps both HTML files with the same value. The build number identifies the generated documentation independently of the selected COMInterface release. Verify that both builds open and that release switching preserves navigation where the destination is available.
