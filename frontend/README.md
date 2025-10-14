# Hackathon Landing Page MVP

This is a **Next.js 15 + TailwindCSS** starter project with **ESLint + Prettier** configured for fast development.  
It includes:

- Landing Page (`/`) with Header, Hero, FAQ, Footer
- Login Page (`/login`)
- Fully responsive, TailwindCSS based components
- Linting and formatting for clean code

---

## Tech Stack

- [Next.js 15](https://nextjs.org/) (App Router)
- [TailwindCSS 4](https://tailwindcss.com/)
- [TypeScript](https://www.typescriptlang.org/)
- ESLint with Next.js recommended config
- Prettier for code formatting
- Optional: `prettier-plugin-tailwindcss` for class sorting

---

## Project Setup

### 1. Install dependencies

```bash
npm install
````

### 2. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

---

## Scripts

| Script                 | Description                       |
| ---------------------- | --------------------------------- |
| `npm run dev`          | Starts the development server     |
| `npm run build`        | Builds the project for production |
| `npm run start`        | Starts the production server      |
| `npm run lint`         | Runs ESLint and auto-fixes issues |
| `npm run format:check` | Checks Prettier formatting        |
| `npm run format:write` | Auto-formats code with Prettier   |
| `npm run clean`        | Runs lint + format together       |

---

## ESLint & Prettier Configuration

* **ESLint**: `eslint.config.mjs`

  * Next.js recommended rules: `next/core-web-vitals` + `next/typescript`
  * TypeScript plugin: `@typescript-eslint`
  * Prettier plugin: `eslint-plugin-prettier`
  * Optional Tailwind classnames check: `eslint-plugin-tailwindcss` (if installed)

* **Prettier**: `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "all",
  "arrowParens": "always",
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

---

