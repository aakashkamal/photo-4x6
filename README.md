# 4×6 photo: crop, compress, download

**Live:** https://aakashhhhhhhhh.github.io/photo-4x6/

Upload any photo. It is cropped to a 4:6 portrait, compressed under 2 MB and downloaded as a JPEG. Everything runs in the browser, so the photo is never uploaded.

## How it works

1. **Decode.** The page loads the photo into an `<img>`, so the browser applies the EXIF rotation and sideways phone photos come out upright. Safari decodes HEIC natively. Other browsers load a libheif WASM decoder ([heic2any](https://github.com/alexcorvi/heic2any)), and only when a HEIC file arrives.
2. **Crop.** It takes the largest 2:3 frame that fits: centred across for wide photos, and slightly high for tall ones. You can drag the frame, or move it with the arrow keys.
3. **Resize.** The output is at most 1200×1800, which is a 4×6 inch print at 300 dpi. Smaller photos are never upscaled. Only the crop area is drawn, so a 48 MP photo never needs a full-size canvas.
4. **Compress.** It saves a JPEG at quality 0.92. If that's over 2 MB, it binary-searches the quality down to 0.5. If it's still over, it shrinks the image by 20% and repeats.

## Tested

Tested in Chrome 159, Brave 159 and Safari on iOS 27 (simulator), with an automated set of checks. They cover:
- sideways JPEGs (EXIF orientations 3, 6 and 8)
- sideways HEICs up to 13 MB
- a 48 MP photo, panoramas, very tall photos and tiny photos
- transparent PNG, CMYK, grayscale and GIF
- empty, fake and SVG files
- the HEIC decoder being unavailable (offline)

To try the compression fallback, add `?maxkb=300` to the URL. That forces a 300 KB limit.

## Run locally

It's one HTML file with no build step:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
