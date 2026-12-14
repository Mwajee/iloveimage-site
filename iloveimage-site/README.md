# iLoveImage.app

Free online image tools that run in the browser. No uploads, no accounts, no watermarks.

Live site: https://iloveimage.app

## What is in this repo

The site runs on WordPress. Each page is a self-contained block of HTML, CSS and JavaScript that is pasted into a Custom HTML block in the page editor.

| File | Live page |
|---|---|
| pages/home.html | / |
| pages/tools/compress-image.html | /tools/compress-image/ |
| pages/tools/image-converter.html | /tools/image-converter/ |
| pages/tools/resize-image.html | /tools/resize-image/ |
| pages/tools/crop-image.html | /tools/crop-image/ |
| pages/tools/split-image.html | /tools/split-image/ |
| pages/tools/combine-image.html | /tools/combine-image/ |
| pages/tools/aspect-ratio-finder.html | /tools/aspect-ratio-finder/ |
| pages/terms-of-service.html | Terms of Service page |
| pages/privacy-policy.html | Privacy Policy page |

## How to update a page

1. Edit the file in this repo.
2. In WordPress, open the page and click the Custom HTML block.
3. Replace everything in the block with the new file contents and click Update.
4. Purge the cache in LiteSpeed Cache.

## Rules for the tool JavaScript

- Do not use the characters `&&`, `<` or `>` inside script code. WordPress rewrites them and breaks the tool.
- FAQ text on the page must match the FAQPage schema exactly.
- Use one BreadcrumbList only, set by Rank Math.
