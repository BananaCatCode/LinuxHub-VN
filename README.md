# LinuxHub VN 4.1

All-in-One Linux Platform for the Vietnamese community. Built as a static-first website, ready for GitHub Pages.

## Included

- Professional responsive interface with dark/light themes.
- Global search (`Ctrl+K` / `Cmd+K`).
- Local bookmarks, recently visited sections, learning progress, data export and reset.
- Distro Finder, manual hardware recommender, distro comparison and DE/WM reference table.
- Installation and Dual-Boot checklist.
- Chmod calculator, command explainer, package-manager syntax converter and virtual terminal sandbox.
- Application catalog and a review-first `setup.sh` generator.
- Learning roadmap, Rice gallery and troubleshooting center.
- Basic PWA manifest and service worker for app-shell caching.

## Publish on GitHub Pages

1. Download and extract `LinuxHub_VN_v4.1.zip`.
2. Upload the **contents** of this folder to the root of your `LinuxHub-VN` repository. `index.html` must be at the repository root, with `assets/`, `manifest.webmanifest` and `sw.js` beside it.
3. Commit to the `main` branch.
4. Open **Settings → Pages** and set source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Open the Pages URL after deployment finishes.

Do not upload only the ZIP file: GitHub Pages will not extract it automatically.

## Run locally

The site can be opened directly through `index.html`. For service-worker / installable PWA testing, serve the folder over HTTP, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` from this folder.

## Privacy and limitations

- Bookmarks, recently viewed sections, theme and learning progress are stored in this browser's `localStorage`. No account or remote sync is included.
- The hardware recommender uses information entered by the visitor. Browsers do not expose reliable Wi-Fi, touchpad or driver compatibility details to ordinary web pages.
- The Terminal Playground uses an in-memory virtual filesystem. It does not execute shell commands and cannot access the host computer.
- Command Explainer uses a local rules dictionary. It is not a shell parser or a guarantee that a command is safe.
- The generated `setup.sh` must be reviewed before execution. It only uses the selected package manager and configured repositories; it does not install third-party repositories. Fcitx5 is the framework only; the Bamboo engine may require distro-specific setup. TLP is installed but not automatically enabled.
- No API key, analytics SDK, external font or CDN is required by the website itself.

## Updating

Increment the service-worker cache name in `sw.js` when changing cached assets so returning visitors receive the new version. Keep `index.html` and all referenced files at the repository root / relative paths shown in the project.
