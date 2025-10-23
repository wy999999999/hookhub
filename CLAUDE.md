# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 application (App Router) with TypeScript, React 19, and Tailwind CSS 4. The project follows Next.js App Router conventions with server components by default.

## Development Commands

### Running the Development Server
```bash
npm run dev
```
The app runs at http://localhost:3000. Hot reload is enabled.

### Building for Production
```bash
npm run build
```
Creates an optimized production build in `.next/`.

### Starting Production Server
```bash
npm start
```
Runs the production build (must run `npm run build` first).

### Linting
```bash
npm run lint
```
Runs ESLint with Next.js configuration for TypeScript files.

## Project Structure

- `app/` - Next.js App Router directory
  - `layout.tsx` - Root layout with Geist fonts and global styles
  - `page.tsx` - Home page component
  - `globals.css` - Global styles with Tailwind imports and CSS custom properties
  - `favicon.ico` - Site favicon
- `public/` - Static assets (SVG icons and images)
- `tsconfig.json` - TypeScript configuration with path alias `@/*` pointing to root

## Architecture Notes

### Styling System
- Uses Tailwind CSS 4 with PostCSS integration
- CSS custom properties defined in `globals.css` for theming:
  - `--background` and `--foreground` for light/dark mode
  - `--font-geist-sans` and `--font-geist-mono` for typography
- Dark mode via `prefers-color-scheme` media query
- Tailwind theme extended inline with `@theme inline` directive

### Font Configuration
- Geist Sans and Geist Mono loaded via `next/font/google`
- Fonts are loaded as CSS variables in the root layout
- Variables: `--font-geist-sans` and `--font-geist-mono`

### TypeScript Configuration
- Target: ES2017
- Strict mode enabled
- Path alias `@/*` maps to project root (e.g., `@/app/page.tsx`)
- Uses `jsx: "react-jsx"` (automatic JSX runtime, no React import needed)

### ESLint Configuration
- Uses flat config format (`eslint.config.mjs`)
- Extends `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`
- Ignores: `.next/`, `out/`, `build/`, `next-env.d.ts`

## Next.js App Router Conventions

- Server Components by default (no `"use client"` directive needed)
- Add `"use client"` directive only when using hooks, event handlers, or browser APIs
- Metadata exported from `layout.tsx` for SEO
- File-based routing: files in `app/` directory create routes automatically
