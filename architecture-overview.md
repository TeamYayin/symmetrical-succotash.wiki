# Architecture & Tech Stack

This document outlines the core architecture and technical stack used for the Yayin AI Lab website. The site is designed for performance, maintainability, and scalability.

## Tech Stack

* **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
* **Styling**: [TailwindCSS](https://tailwindcss.com/)
* **Content Management**: Local MDX files via `next-mdx-remote` and `gray-matter`
* **Language**: TypeScript
* **Design System**: "Engineered Elegance" (Strict UI constraints focusing on typography, grid, and minimal border radiuses)

## Folder Structure

The project is structured entirely within the `src/` directory to separate source code from configuration files.

```text
src/
├── app/                  # Next.js App Router (pages and layouts)
│   ├── layout.tsx        # Global HTML layout and fonts
│   ├── page.tsx          # Homepage
│   └── portfolio/        # Portfolio routing and dynamic pages
├── components/           # Reusable React components
│   ├── ui/               # Base UI elements (Buttons, Cards, Headers)
│   ├── layout/           # Structural elements (Navbar, Footer)
│   └── sections/         # Complex homepage sections
├── content/              # MDX files acting as our database
│   ├── projects/         # Portfolio case studies (.mdx)
│   └── pages/            # Standard pages like Terms & Conditions
└── lib/                  # Utility functions (e.g., mdx parsing logic)
```

## State & Data Fetching

Because this is a content-driven site rather than a highly interactive web app, we rely heavily on **React Server Components (RSC)**.
Data (such as project portfolios) is fetched directly from the local file system (`src/content`) using Node's `fs` module inside server components. This ensures zero client-side JavaScript is sent for content fetching, resulting in instantaneous page loads.
