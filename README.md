# Portal Photo Sizer

Resize and compress a photo to a **target KB** and optional maximum dimensions, entirely in your browser — no upload, no account.

**Live demo:** https://samirhail917-collab.github.io/portal-photo-sizer/

## The problem

Application portals frequently reject photos and scanned documents for being a few kilobytes too large, or a few pixels too wide. The usual workaround is uploading identity documents to an unknown "compressor" website and guessing at a quality slider until the result happens to fit.

This project was built after studying people asking for a better option in public GitHub issue trackers, including:

- [mishraak247/kaamdabba#4 — “portal-ready: resize photos/docs to exact portal KB + dimension limits, in-browser”](https://github.com/mishraak247/kaamdabba/issues/4)
- [minimo-pro/minimo_photo#31 — “[FEATURE] Compress photos to a target file size”](https://github.com/minimo-pro/minimo_photo/issues/31)
- [rupantar/rupantar#6 — “Photo Compressor with Target File Size and Dimension Controls”](https://github.com/rupantar/rupantar/issues/6)

Those issues describe the problem; **no code was copied from those projects**. The implementation here is original, apart from the credited open-source library below.

## Features

- Drag-and-drop or file picker, plus a generated sample image for trying it without a photo
- Custom maximum file size in KB, with generic presets (20 KB–1 MB)
- Optional maximum width and height in pixels, preserving aspect ratio
- JPEG, WebP or PNG output, with a chosen background colour for transparency
- Exact result size, dimensions and percentage saved, with a clear under/over-target badge
- A plain warning if the target cannot be reached, instead of silently returning an oversized file
- Everything runs locally: your image is never uploaded by this tool

## How it works

1. The open-source [browser-image-compression](https://github.com/Donaldcwl/browser-image-compression) library by Donaldcwl (MIT licence) makes a first compression pass in the browser, loaded from the jsDelivr CDN.
2. This project then **verifies** the result against both the byte target and the dimension box.
3. If the first pass does not fully fit — or the CDN is unavailable — an original local canvas fallback in `index.html` searches quality, then gradually reduces dimensions, until the file fits or the smallest usable result is found.

To stay safely under a portal limit, 1 KB is treated as 1,000 bytes.

## Honest limits

- Presets are generic examples only. Always check the exact size, dimension and format rules on your portal.
- Very small targets for detailed photos will reduce dimensions and quality. PNG may not reach small targets at all; JPEG is usually best for photos.
- Re-encoding usually removes camera metadata such as EXIF, which is good for privacy, but always check the downloaded result before submitting it.
- The library is fetched from a CDN when the page opens, so the first page load needs a network connection. Your image data itself is processed locally.

## Run it yourself

Open `index.html` in a browser, or serve this repository with any static host. There is no build step.

## Credits and licence

- Compression library: [browser-image-compression](https://github.com/Donaldcwl/browser-image-compression) by Donaldcwl, used under its MIT licence. Thank you.
- Problem research: the issue reporters linked above.
- This project is released under the MIT licence — see [LICENSE](LICENSE).
