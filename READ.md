# Xpyloads v1.0.0 — Liquid Glass Desktop Release

## Upload these files to the GitHub Release

- `Xpyloads-Setup-1.0.0.exe` — the small web/bootstrap installer (under 25 MB).
- `Xpyloads-1.0.0-full.7z` — the full Windows application package downloaded by the installer.
- `SHA256SUMS.txt` — SHA-256 checksums for both binaries.

The installer is intentionally small. During setup it downloads the matching full package from the same GitHub Release, then installs Xpyloads normally. Users need an internet connection during installation.

## Important before publishing

In `package.json`, replace this placeholder with the final release asset URL:

```json
"appPackageUrl": "https://github.com/OWNER/REPOSITORY/releases/download/v1.0.0/Xpyloads-1.0.0-full.7z"
```

For example:

```json
"appPackageUrl": "https://github.com/your-name/your-repository/releases/download/v1.0.0/Xpyloads-1.0.0-full.7z"
```

After changing that URL, rebuild with `npm run dist` and replace the two binaries in this folder. The current bootstrap executable was built with the `OWNER/REPOSITORY` placeholder and is not ready to distribute until rebuilt with your actual repository URL.

## GitHub release steps

1. Create a tag named `v1.0.0`.
2. Create a GitHub Release for that tag.
3. Upload the three files in this folder.
4. Publish the release.
5. Test the small installer on a clean Windows machine. Confirm that it downloads the full package and creates the Xpyloads shortcut.

The installer is unsigned, so Windows SmartScreen may show a warning on first launch.

## SHA-256 verification

From PowerShell in this folder:

```powershell
Get-FileHash .\Xpyloads-Setup-1.0.0.exe -Algorithm SHA256
Get-FileHash .\Xpyloads-1.0.0-full.7z -Algorithm SHA256
```

Do not upload `node_modules/`, `data/`, `downloads/`, `tmp/`, or `release/win-unpacked/`.
