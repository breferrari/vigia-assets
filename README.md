# vigia-assets

The brand images for [vigia](https://github.com/breferrari/vigia): the mark, the wordmark, and the banner, hero and social preview built from them. They live here, not in vigia, so the files vigia ships don't carry them and a published README keeps the images it was published with.

| File | What it is |
|---|---|
| `logo.png` | The mark: a porthole with a radar sweep over changed lines. Square, transparent, at full size |
| `logo-flat.png` | The mark in a flatter style, with simpler shading and bolder lines, for places where the full mark is too detailed. Square, transparent, 2048 wide |
| `logo-1024.png` to `logo-16.png`, `favicon.ico` | The mark at fixed sizes. The favicon holds 16, 32 and 64 |
| `wordmark.png`, `wordmark-light.png` | The `vigia` wordmark alone: white for dark backgrounds, dark for light ones |
| `lockup.png`, `lockup-light.png` and their `-1200` twins | The mark beside the wordmark, transparent, at full size and 1200 wide |
| `divider.png` | A line with a glowing dot at its centre, transparent |
| `banner.png`, `banner-light.png` | The README header, 2080 by 400: mark, wordmark, divider and tagline |
| `hero.png` | A taller header with the same parts, on its own dark background |
| `social-preview.png` | The repository's social preview, 1280 by 640 |
| `banner.html`, `banner-light.html`, `social-preview.html` | The pages the banners and the social preview are rendered from |
| `preview.svg` | The vigia screen the social preview shows, copied from vigia's `assets/preview.svg` at commit 6641331119910da6a60022aab46dde6138f6f83b |

A dark image has a `-light` twin where the README needs one, so the README shows it in the reader's theme. The name without a suffix is the dark one.

Every PNG is compressed losslessly with `oxipng -o 4 --strip safe`.

## Regenerating

The banners and the social preview are screenshots of their pages, taken in a headless Chromium at the page's own size with a device scale of 1:

```sh
chromium --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=2080,400 --screenshot=banner.png banner.html
chromium --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=2080,400 --screenshot=banner-light.png banner-light.html
chromium --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1280,640 --screenshot=social-preview.png social-preview.html
oxipng -o 4 --strip safe banner.png banner-light.png social-preview.png
```

The pages set their text in Helvetica Neue, so a render on a machine without it differs. The mark, wordmark, lockups, hero and divider are source images and are not generated here.

In the banners the wordmark is 1.22 times as wide as the mark, the proportion the lockups have. Keep it when changing a page.

## How vigia uses it

vigia's README names each image by its raw URL at a commit of this repository: `https://raw.githubusercontent.com/breferrari/vigia-assets/<commit>/<file>`. A change here reaches the README only when vigia moves that commit, in a pull request of its own. A README already published to crates.io keeps the commit it was published with, so its images never change under it.

To change an image: open a pull request here, then one in vigia that moves the commit.

The social preview is set by hand in vigia's repository settings, from `social-preview.png`.
