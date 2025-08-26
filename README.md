# AstroVed (Next.js port)

This is a Next.js + Tailwind port of the provided Django templates. It keeps the same Tailwind classes and Font Awesome icons via CDN.

## Quickstart
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Where things live
- `app/layout.tsx`: Global layout (ported from Django `base.html`)
- `app/page.tsx`: Home (from `core/home.html`)
- `app/contact/page.tsx`: Contact page
- `app/accounts/login/page.tsx`: Login
- `app/accounts/register/page.tsx`: Register (simplified stepper)
- `app/astrology/dashboard/page.tsx`: Dashboard (placeholder)
- `app/astrology/chart-view/page.tsx`: Chart view (placeholder)
- `app/astrology/predictions/page.tsx`: Predictions (placeholder)

## Notes
- Real authentication and dynamic data are not wired; the UI is static-ready.
- Icons use the Font Awesome CDN in `layout.tsx`.
- Styling / animations from Django `base.html` are moved to Tailwind config and `app/globals.css`.
