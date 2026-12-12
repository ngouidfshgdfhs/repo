# WA Modern Repo

APT repository for **WA Modern** (WhatsApp client for iOS 11–15).

Compatible with **Cydia**, **Sileo**, **Zebra**, and **Melder**.

## Add the repo

1. Create a new **public** GitHub repository (e.g. `wamodern-repo`).
2. Upload **all files and the `debs/` folder** from this package to the root of that repo.
3. Enable **GitHub Pages** (Settings → Pages → Source: Deploy from a branch → `main` / root).
4. Your repo URL will be:

   ```
   https://YOUR_USERNAME.github.io/wamodern-repo/
   ```

5. In Cydia / Sileo / Zebra / Melder → Sources → Add the URL above.

## Packages included

| Package              | Architecture   | Version | Type     |
|----------------------|----------------|---------|----------|
| com.example.wamodern | iphoneos-arm   | 1.0     | Rootful  |
| com.example.wamodern | iphoneos-arm64 | 1.0     | Rootless |

- **Rootful** → older jailbreaks (unc0ver, checkra1n, etc.)
- **Rootless** → Dopamine, palera1n rootless, etc.

## Notes

- No `index.html` is included (pure APT repo).
- Maintainer/Author fields in the debs are placeholders (`You <you@example.com>`). Edit the control files and rebuild the debs if you want different credits.
