# WeversAI

A modern AI portfolio website built with Vite, React, TypeScript, Tailwind CSS, and Supabase.

## Features

- Responsive landing page with sections for hero, services, portfolio, testimonials, and contact
- AI chatbot / generative AI integration using Google GenAI and Supabase serverless function
- Supabase-backed data and integration support
- Shadcn/ui-inspired component library for accessible UI primitives
- React Router-based page navigation and polished animations

## Tech Stack

- Vite
- React + TypeScript
- Tailwind CSS
- Supabase
- Google GenAI
- Radix UI / shadcn-style components
- React Query
- Zod

## Getting Started

### Requirements

- Node.js 20+ recommended
- npm or bun installed

### Install Dependencies

```bash
npm install
```

### Run the Development Server

```bash
npm run dev
```

Open the local URL shown in the terminal to view the app.

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

- `src/` - main application source code
  - `components/` - reusable UI components and sections
  - `hooks/` - custom React hooks
  - `integrations/` - Supabase client and types
  - `lib/` - utility helpers
  - `pages/` - route pages
- `public/` - static assets
- `supabase/` - Supabase configuration and serverless functions

## Supabase + AI Integration

This project includes a Supabase function under `supabase/functions/ai-chat/index.ts` for AI chat interactions.

To use Supabase features, configure your Supabase project details in the appropriate client files.

## Customize

- Update brand content in `src/App.tsx` and page components
- Modify styling using Tailwind classes and `src/index.css`
- Extend AI features in `supabase/functions/ai-chat/index.ts`

## Notes

- The repository is set up as a private Vite React app
- Use `npm run lint` to validate code with ESLint

## Author

Sofian Hidayat

> AI Website Portfolio built with modern web technologies.
