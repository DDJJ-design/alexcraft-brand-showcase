# ALEXCRAFT Brand Guidelines & Packaging Showcase

## Directory Structure

```txt
alexcraft-brand-showcase/
  public/
    assets/
      brand/                 # Logo and palette board images
      packaging/             # Original packaging showcase files
  src/
    components/
      Header.tsx
      SectionTitle.tsx
      ColorPalette.tsx       # Brand color matrix and color-card preview
      PackagingGrid.tsx      # Responsive 16:9 / 4:3 packaging grid
      ShowcaseLightbox.tsx   # Zoom + original download lightbox
      PasswordGate.tsx       # Optional client-side password gate
    data/
      brand.ts               # Palette data and local packaging asset paths
    utils/
      assets.ts              # Public asset path and download helper
    App.tsx
    main.tsx
    styles.css
  .env.example
  index.html
  package.json
  tsconfig.json
  vite.config.ts
```

## Install

```bash
npm install
npm run dev
```

On this Windows machine, PowerShell may block `npm.ps1`; use:

```bash
cd /d E:\美工\2026\五月\codex\alexcraft-brand-showcase
npm.cmd install --cache .\.npm-cache
npm.cmd run dev
```

For direct double-click preview after build, open:

```txt
open-site.html
```

or:

```txt
dist/index.html
```

## Required Packages

- `yet-another-react-lightbox`: high-resolution modal preview.
- `yet-another-react-lightbox/plugins/zoom`: pinch, double-click, wheel, and drag zoom.
- `yet-another-react-lightbox/plugins/download`: lightbox download button.
- `lucide-react`: minimal interface icons.
- `tailwindcss` + `@tailwindcss/vite`: Tailwind CSS Vite integration.

## Password Protection

The included `PasswordGate` is optional. Add a local `.env` file:

```env
VITE_SHOWCASE_PASSWORD_SHA256=your_sha256_hash_here
```

Generate a hash:

```bash
node -e "crypto.subtle.digest('SHA-256', new TextEncoder().encode('your-password')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))"
```

Important: this is only a light front-end gate. For real confidentiality, use Vercel Authentication, Vercel password protection, or a server-side middleware / basic-auth layer, because public assets can still be requested directly if someone knows the URL.

## Deployment Notes

- `vite.config.ts` uses `base: "./"` so the build works on GitHub Pages subpaths and Vercel.
- Images in `public/assets/packaging/` are served as original files for download.
- For very large 4K libraries, add generated thumbnails later and keep originals only for the lightbox/download source.

## Share as a Link

The current client-ready website is in:

```txt
dist/
```

Recommended free deployment:

1. Create a Vercel account.
2. Import this project folder.
3. Use the included `vercel.json`.
4. Vercel will serve the existing `dist` folder directly.

This avoids rebuilding and preserves the hand-optimized static `dist/index.html`.
