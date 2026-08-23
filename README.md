# RITA Infrastructure Website

Responsive civil construction and engineering website for **RITA Infrastructure**, based in Kalaiya, Bara, Nepal.

The site presents the company's core services — building construction, road construction, bridge construction, and Detailed Project Report (DPR) preparation — using a premium industrial visual system.

## Tech stack

- React 19
- Vite 8
- CSS with responsive layouts and motion effects
- Google Fonts: Manrope and DM Mono
- Remote construction imagery from Unsplash

## Getting started

```bash
npm install
npm run dev
```

The development server runs at `http://localhost:5173`.

Create a production build with:

```bash
npm run build
```

## Editing company details

Company contact information is defined at the top of `src/index.jsx`:

```js
const company = {
  name: 'RITA Infrastructure',
  location: 'Kalaiya, Bara, Nepal',
  phone: '9743640107',
  email: 'ritainfrastructure9@gmail.com',
}
```

Services, DPR process stages, placeholder projects, credentials, and client categories are also kept in structured arrays in `src/index.jsx` so they can be replaced as verified information becomes available.

## Content safeguards

The site intentionally uses placeholders for unverified project counts, experience, projects, registrations, certifications, and client organizations. Replace these only with approved company information.

## Main sections

- Hero and company positioning
- Capability statistics and service ticker
- About and company values
- Core services
- Placeholder project portfolio
- DPR engineering process
- Why RITA Infrastructure
- Field capability
- Credentials and client categories
- Service area
- Contact enquiry form
- Footer navigation

## Deployment

The project is a standard Vite app and can be deployed to Vercel, Netlify, Cloudflare Pages, or any static hosting provider that supports Vite builds. Use `npm run build` and publish the generated `dist` directory.
