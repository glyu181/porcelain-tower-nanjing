# What Past Is Rebuilt? The Porcelain Tower of Nanjing

An interactive historical atlas and illustrated essay by Gongfu Lyu, created for ARTH008 (East Asia Architecture & Ecology), Swarthmore College.

The project follows the Nanjing Porcelain Pagoda through its materials, historical images and objects, archaeological remains, physical reconstruction, and digital reconstruction in *Jiangnan Baijing Tu*. The atlas also includes the Metropolitan Museum of Art's 2026 exhibition context and related objects.

## Explore locally

Open a terminal in this directory and run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/> in a browser. Stop the server with Ctrl+C. A direct double-click on `index.html` is not recommended because modern browsers may block the atlas's local JSON and JavaScript requests under the file:// protocol.

All runtime files (images, fonts, JavaScript libraries, geographic data and map tiles) are included. Accessing external source links requires an internet connection. No database, API key, ChatGPT subscription, or npm build is needed.

## Publish with GitHub Pages

1. Create an empty GitHub repository, for example `porcelain-tower-nanjing`. Choose the repository visibility carefully (see the rights note below).
2. Copy all files and folders from this directory into the root of the repository, including the hidden `.nojekyll` file, and commit them to the `main` branch. If using Git rather than the web interface:

   ```bash
   git init
   git add .
   git commit -m "Add Porcelain Tower historical atlas"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/porcelain-tower-nanjing.git
   git push -u origin main
   ```

3. In the GitHub repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. GitHub Pages will show the deployed address, normally `https://YOUR-USERNAME.github.io/porcelain-tower-nanjing/`.

See [GitHub's official Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). Pages sites are generally public even when their source repository is private. Check the repository and Pages access rules for your account before publishing a course project.

## Project structure

| File or folder | Contents |
| --- | --- |
| `index.html` | Interactive Atlas homepage |
| `essay.html` | Illustrated essay, notes and bibliography |
| `sources.html` | Annotated sources, image credits and map methodology |
| `atlas.js` | Interactive map, stories, layer navigation and image viewer |
| `canvas-map.js` | Canvas fallback for browsers without WebGL |
| `archive.js` | Sources and evidence register |
| `style.css` | Responsive visual design |
| `data/` | Stories, figure descriptions and annotated references |
| `geo/` | Geographic features, relief and map tiles |
| `assets/` | Image and icon files |
| `vendor/` | MapLibre, fonts and corresponding license texts |

The files use relative paths, so the Atlas can be hosted at the root of a domain or in a GitHub Pages project subdirectory. The current export retains the original site's source captions, evidence notes and map-location qualifications.

## Sources, credits and rights

This export preserves the original credited research materials for private coursework and review. It is not a blanket open-source or open-image license. The image captions, annotated source archive, essay notes and bibliography contain credit information and source links. Individual artworks, game illustrations, photos and research figures have their own rights status; no new permission to publicly redistribute them is granted by this archive.

Some sources are identified as public domain, CC0, CC BY or CC BY-SA. Other sources, including screenshots of *Jiangnan Baijing Tu* and some photographs or published research figures, do not have a verified open reuse license recorded here. Review permission before publishing those materials publicly, and replace or restrict them if appropriate. A citation is not itself a redistribution license. The repository should remain private until that review if wider distribution is not yet authorized. No repository-wide license is asserted.

MapLibre GL JS (5.9.0) and the fonts retain their included licenses in `vendor/`. The basemap uses Natural Earth Gray Earth and regional water data; local geographic information incorporates OpenStreetMap contributors' data (ODbL). The Sources page contains the full cartographic notes and links.

## Export information

Snapshot of the Atlas as of December 16, 2026. The latest Nanjing marker opens an integrated choice between the physical temple site and digital reconstruction. The original interactive experience, writing, assets and citations are preserved. This standalone copy is not connected to the original site's hosting or automatic updates.
