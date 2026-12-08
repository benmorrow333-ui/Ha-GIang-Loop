# Sailsfly · Hà Giang

The full Sailsfly website. index.html is the Home page; every other page, photo and video sits next to it in this one folder (no subfolders).

## Replacing the live site on GitHub

1. Open the repo on github.com.
2. Click Add file > Upload files and drag in every file from this folder at once (select the files, not the folder). Files with the same name replace the old ones.
3. Click Commit changes.

GitHub Pages republishes within a minute or two. Hard-refresh (Ctrl+Shift+R / Cmd+Shift+R) to see the new version.

## Forms

The Plan a Trip form and the enquiry form on the Hà Giang Loop page send to the Make webhook
(hook.us2.make.com/vihdcb1puudu7nwj5zf9gnl2gv2d8e7t). `summary` holds the whole enquiry as one message.

## SEO files (added December 2026)

- robots.txt and sitemap.xml: after uploading, submit https://sailsfly.com/sitemap.xml in Google Search Console.
- .nojekyll: stops GitHub Pages from hiding files that start with an underscore (_ds_bundle.js). Keep it.
- .image-slots.state.json: an empty settings file the photo component looks for; prevents a 404 on every page.
- Both dot-files are hidden on a Mac. In Finder press Cmd+Shift+. to show them before dragging the files into GitHub.
