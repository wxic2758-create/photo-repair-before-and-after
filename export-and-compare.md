# Exporting one repaired photo and comparing the copy

The single-photo workflow has a simple end state: a full-size PNG at the original dimensions as oriented on screen, with the source file untouched. That makes the comparison step cheap and repeatable.

- Choose a JPEG or PNG from the device. If the picture was taken sideways, judge the area to repair in the displayed orientation, because orientation information changes what "full size" means on export.
- Paint the brush mask over the whole mark, including any faint outline. A partial outline tends to survive as a thin light or dark ring.
- Inspect the preview before committing: inpainting estimates a fill, it does not recover the original pixels.
- Save the PNG, then open the downloaded file separately. Check the corner against the rest of the backdrop and look for unusually light or dark patches.

If a browser cannot open a file, try another copy of it before assuming the file is broken. For a walkthrough of these steps and a [free watermark remover](https://watermarkremovernow.com/) that runs without uploading the image, see the tool's homepage. Batch ZIP export and reusable repair settings belong to its paid plans; the free path deliberately stops at one photo at a time.
