# Sveinssons Website

A professional portfolio website for Sveinssons web development business.

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Features

- **Sticky Glass Navbar**: Modern glassmorphism effect that changes on scroll
- **Hero Section**: Beautiful background image with overlay and call-to-action
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Modern Tech Stack**: Next.js 14, React 18, TailwindCSS, TypeScript

## Project Structure

- `app/` - Next.js app directory
- `app/page.tsx` - Main home page with hero section and navbar
- `app/layout.tsx` - Root layout component
- `app/globals.css` - Global styles with Tailwind and custom glass effects
- `images/` - Static images including bg-blue.png
- `components/` - Reusable React components (to be added)

## Customization

- Background image: Update `bg-hero-bg` in `tailwind.config.js`
- Glass effect intensity: Modify `.glass` and `.glass-dark` classes in `globals.css`
- Colors: Update Tailwind color classes throughout the components

## Build & Deploy

```bash
npm run build
npm start
```
