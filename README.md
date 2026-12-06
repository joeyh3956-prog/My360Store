# Joey's 360 Store

A custom repository for **Derf's Xbox 360 Homebrew Store**.

## Repository URL

After GitHub Pages is enabled, enter this URL into Derf's Homebrew Store:

`https://joeyh3956-prog.github.io/My360Store/repository.ini`

## Enable GitHub Pages

1. Open this GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Save, then wait for GitHub Pages to publish.

## Categories

- `Apps.ini` — applications (installs to the configured Apps folder)
- `Homebrew.ini` — homebrew (installs to the configured Homebrew folder)
- `Dashboards.ini` — dashboards (listed as applications)
- `Emulators.ini` — emulators
- `Scripts.ini` — scripts (custom path required for each item)
- `Other.ini` — other files (custom path required for each item)

## Adding an item

Use a unique section name and the exact case-sensitive field names:

```ini
[UniqueItemID]
itemTitle=Display name
itemVersion=1.0
itemAuthor=Author name
itemSize=10MB
path=FolderName
itemDescription=Short description
dataurl=https://example.org/your-authorised-download.7z
```

For an item to install, replace the example values with real details and a direct download URL to a file you are permitted to redistribute. Do not leave placeholder URLs in a published item.

Derf's store supports 7z archives. Unsplit 7z archives must be under 350MB; larger archives can be split into numbered parts using `dataurlpart2`, `part2path`, and so on. Avoid `!` and `+` in filenames.

## Important

This starter repository contains no third-party binaries or copyrighted game content. It creates the catalogue structure; it will appear empty until you add valid entries and authorised downloads.

Unofficial community project; not affiliated with Microsoft.
