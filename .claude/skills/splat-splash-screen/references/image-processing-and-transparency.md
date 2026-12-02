# Image preparation, resizing and transparency

## Two distinct rendering paths

- `ImageFileHelper.UsesPerPixelAlpha` selects `.png` and `.ico` by trimmed extension, ordinal-ignore-case, not by inspecting the format or pixel alpha. Preserve that dispatch and test case/misleading extensions if changing it. Other GDI+-decodable images use the color-key path (documented JPG/JPEG, BMP, GIF). Do not claim animated PNG or ICO frame selection support; inspect decoder behavior if requested.
- Per-pixel alpha: `SplatLauncher.CreateRequest` produces a detached 32bpp ARGB bitmap, with explicit resize if supplied; `TransparencyKey=Color.Empty`. `AlphaBlendedForm` consumes it with UpdateLayeredWindow. Do not replace real alpha with a transparency key or pretend WinForms form Opacity is an equivalent rendering mechanism.
- Other images: retain original `Image` for the PictureBox. `TransparencyKeyFinder` selects an opaque RGB absent from visible source pixels; form BackColor and TransparencyKey use the same value. With /Resize, `PictureBoxSizeMode.Zoom` fits the source into the requested window bounds (aspect ratio preserved, possible letterboxing). PNG/ICO resize instead explicitly draws into the requested size (may stretch). Do not homogenize these differences silently.
- Image objects belong to SplashRequest, not the PictureBox or native HBITMAP. Any intermediate bitmap is independently owned. GDI+ decoding/resize exceptions are converted to `SplashImageException` as currently defined; do not swallow unexpected native/presenter failures.

## Resizing contract

- `ImageResizer.ToArgb32` creates a new Bitmap(image) with pixel dimensions independent of DPI; verify the promised 32bpp ARGB on Windows for indexed/other formats. No mutation of source. `Resize` validates positive width/height, returns a new Format32bppArgb bitmap of exact dimensions.
- Keep CompositingMode.SourceCopy, HighQuality compositing, HighQualityBicubic interpolation, HighQuality pixel offset/smoothing and ImageAttributes.WrapMode.TileFlipXY. Draw using GraphicsUnit.Pixel and source/destination rectangles, not physical image dimensions. The wrap mode prevents blending edges against transparent outside pixels; don't reintroduce the old +1 pixel workaround.
- Verify exact opaque edges, fully transparent pixels, partial alpha, non-96 DPI source, scaling in both directions, 1x1 and non-square output. Native Windows GDI+ is authoritative; libgdiplus ignores some wrap behavior. Do not weaken assertions to satisfy an alternative renderer.
- Before changing memory policy, account for width*height*4, stride and multiple copies using wide checked arithmetic; validate unreasonable dimensions/decoded image sizes before large allocations where feasible. Current parser allows any positive Int32 size, so resource bounds are a review candidate, not an already implemented limit.

## Color-key algorithm

- `GetVisibleRgbValues` creates a temporary bitmap, locks Format32bppArgb once, reads each row with Marshal.Copy and stride, includes RGB of all pixels with nonzero alpha and ignores fully transparent pixels. Use bit masks &HFF000000 and &HFFFFFF. UnlockBits in Finally and dispose the temporary bitmap even on exceptions.
- `FindUnusedColor` tries opaque KnownColor values in enumeration order, then scans the 24-bit RGB space from zero for the first unused RGB. Never return Transparent. If all 16,777,216 colors are used, it throws InvalidOperationException. Preserve this deterministic fallback and avoid reverting to a full image scan per candidate.
- Investigate interpolation, GIF frame changes and alpha compositing creating colors absent from the source before claiming that the key can never collide with rendered pixels. Avoid copying/scanning huge bitmaps repeatedly or unbounded memory growth in the distinct-color collection. Test signed stride and native offset arithmetic if touched. Optimize only with evidence, preserving exact results for accepted inputs.
