# Unwrap.it recreation

A React/Vite recreation of the captured Unwrap.it `/create` experience, based on the supplied HAR file.

## Run locally

```bash
npm install
npm run dev
```

## Included

- Five-step gift creation flow: recipient/occasion, wrapping, keepsakes, letter, and review.
- Paper and ribbon selection with a live parcel preview.
- Local draft persistence, sticker tray, image selection, letter and optional soundtrack field.
- Local recipient preview route at `/gift/:id` for gifts created in the same browser.

## Scope and limitations

The HAR captured the initial `/create` page and its static resources. It did not include successful gift creation, upload, or recipient-page API traffic. This recreation therefore keeps draft and demo gift data in browser localStorage; it does not claim to reproduce the original server-side gift API, account system, uploads, Spotify metadata lookup, 3D GLB renderer, or unboxing sound/animation. The four captured occasion/sticker image assets are referenced from the original public asset host.
