# Working rules

- Never run `pnpm install`, `pnpm i`, or `pnpm add`; the user installs dependencies.
- Don't run any commands to run checks until I ask you to.
- Do not use the `in` operator for runtime checks or type narrowing. Use a typed discriminator,
  status field, or an explicit type-safe helper instead.
- Everything a visitor sees is in Russian. Section URLs and article slugs are English (see
  ARCHITECTURE.md).
- Medical content: no dosing advice beyond the official labeling, cite sources, every medical page
  shows the disclaimer.

## Illustrations

Use only illustrations by Anastasia Belyanskaya for article visuals. Do not add photographs or AI-generated images.

How drawn illustrations are added or replaced (from ALO-18):

- Crop the frames from the artist's file with ffmpeg; each frame is a PNG.
- Make the AVIF next to each PNG with `sips -s format avif <file>.png --out <file>.avif`. Both files
  go in `public/images/illustrations/<id>/`: pages show the AVIF and keep the PNG as the fallback.
- Add or update the entry in `layers/content/server/content/illustrations.ts` (frames, `width`,
  `height`, caption) and put `::illustration[id]` in the articles.
- Update `updatedAt` in every article that shows the illustration, also when only an image is
  replaced.
- After the deploy, send those pages to IndexNow and Google.
