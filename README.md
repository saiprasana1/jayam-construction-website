# Buildora – Construction Homepage Recreation

A responsive React homepage inspired by the XTRA Construction 2 reference page. Built with Next.js App Router, React, custom CSS and Lucide icons.

# webiste link :
https://jayam-construction-websites.vercel.app/

## Technology
- Next.js 14 (React 18)
- JavaScript / JSX
- CSS (responsive media queries, animations and hover states)
- lucide-react icons

## Requirements
- Node.js 18.17+ (Node 20 LTS recommended)
- npm

## Installation
```bash
npm install
```

## Development
```bash
npm run dev
```
Open http://localhost:3000.

## Production build
```bash
npm run build
npm start
```

## Deployment (Vercel)
1. Push this project to a GitHub repository.
2. Import the repository at https://vercel.com/new.
3. Keep the framework preset as Next.js.
4. Use `npm run build` as the build command and leave the output directory blank/default.
5. Deploy. No environment variables are required for the current demo.

## Dependencies
- `next`: application framework and routing
- `react`, `react-dom`: UI library
- `lucide-react`: icons

## Project structure
```text
construction-homepage/
├── app/
│   ├── globals.css
│   ├── layout.jsx
│   └── page.jsx
├── next.config.mjs
├── package.json
└── README.md
```

## Features
- Responsive sticky header and mobile navigation
- Hero slider controls
- Services, company overview, process, project gallery and testimonials
- Quote request form with client-side validation and demo confirmation
- Search panel, video-style modal and back-to-top control
- Responsive layouts for desktop, tablet and mobile

## Environment configuration
No `.env` file is needed. Images are currently loaded from public image URLs. For production, download and self-host approved image assets in `/public` and replace the URLs in `app/page.jsx`.

## Brief API documentation
There is no backend API in this UI-only assignment implementation. The quote form currently validates inputs in the browser and displays a local confirmation message. To make it production-ready, connect the form submit handler to an API route or CRM endpoint and add server-side validation, spam protection and email delivery.

## Assumptions
- The requested scope is the homepage only, not internal pages linked from the navigation.
- Content and brand name are adapted for a self-contained construction-company demo while following the reference page's section order and visual direction.
- The quote form is a frontend interaction only.

## Known limitations
- This is a close visual recreation, not a pixel-perfect copy of the proprietary WordPress theme.
- Remote Unsplash images and Google Fonts require internet access; replace with licensed/local assets before final submission.
- The video modal is a lightweight placeholder because the reference page does not provide a stable video embed in the extracted page content.
- Search is a visual UI control only; no site-wide search backend is connected.
