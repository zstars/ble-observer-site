# BLE Observer site

Public pages for the BLE Observer Android app: the app page (`index.html`, with its images in `app/`), the privacy policy (`privacy/`), the article (`article/`), the guides (`find-lost-earbuds/`, `export-ble-to-excel/`, `scan-ble-beacons/`; Spanish under `es/`, built with `tools/gen_guide_pages.py` in the app repo) and the foreground-service demo video for Google Play (`fgs-demo.mp4`). `app/` only redirects to the root, for old links. `404.html` is the not-found page, linking to every page. `google03d971c0141f7b35.html` verifies the site in Google Search Console: keep it.

The sources live in the app repository, in `play/`; copy them here when they change.

`a3036ae4e77b72a36fa78123c5981f98.txt` is the IndexNow key: keep it. The site is also in Bing Webmaster Tools (imported from Search Console on 5 December 2026). After publishing changed pages, tell Bing and the other IndexNow engines with:

```bash
curl -X POST https://api.indexnow.org/indexnow -H "Content-Type: application/json; charset=utf-8" \
  -d '{"host":"zstars.github.io","key":"a3036ae4e77b72a36fa78123c5981f98","keyLocation":"https://zstars.github.io/ble-observer-site/a3036ae4e77b72a36fa78123c5981f98.txt","urlList":["https://zstars.github.io/ble-observer-site/CHANGED-PAGE/"]}'
```
