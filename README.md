# 📃 Resume Builder

[![CI](https://github.com/amirsaeed671/resume-builder/actions/workflows/ci.yml/badge.svg)](https://github.com/amirsaeed671/resume-builder/actions/workflows/ci.yml)

Build and download your resume in a few simple steps. No ads, no sign-up, no junk: fill out a form, preview the result, and print it or save it as a PDF.

**Live app:** [https://resume-builder-theta.vercel.app/](https://resume-builder-theta.vercel.app/)

## Features

- A single form covering personal details, about/summary, education, work experience and skills
- Add and remove as many education and experience entries as you need
- Your answers are saved in the browser and filled back in when you return, so you can edit without starting over
- A clean, printable resume template; use the browser's print dialog to save it as a PDF
- No backend and no account: your data never leaves your machine

## Tech stack

| Area      | Choice                                                  |
| --------- | ------------------------------------------------------- |
| Framework | [Next.js](https://nextjs.org/) 9.5 + React 16           |
| Language  | TypeScript                                              |
| Styling   | Tailwind CSS 1.x + `@tailwindcss/ui`                    |
| PDF       | [`react-to-print`](https://github.com/gregnb/react-to-print) |
| Testing   | Jest + ts-jest + React Testing Library                  |
| Quality   | ESLint, Prettier, Husky + lint-staged pre-commit hooks  |
| Hosting   | Vercel                                                  |

## Getting started

Requirements: Node.js 16 and Yarn 1.

```bash
yarn install
yarn dev
```

Then open [http://localhost:3000](http://localhost:3000).

> **Node 17+:** this project uses Next.js 9.5, which bundles webpack 4. Under OpenSSL 3 its builds fail with `ERR_OSSL_EVP_UNSUPPORTED`. Use Node 16, or set `NODE_OPTIONS=--openssl-legacy-provider`.

### Scripts

| Command          | What it does                                        |
| ---------------- | --------------------------------------------------- |
| `yarn dev`       | Start the dev server with hot reload                |
| `yarn build`     | Production build                                    |
| `yarn start`     | Serve the production build                          |
| `yarn test`      | Run the Jest test suite                             |
| `yarn test:cov`  | Run tests with coverage (HTML + Cobertura reports)  |
| `yarn lint`      | Lint `src/` with ESLint                             |
| `yarn format`    | Format `src/` with Prettier                         |

## How it works

1. **`/`**: a landing page explaining the three steps.
2. **`/resume-form`**: the form. On submit, the values are written to `localStorage` (`form_values`) and turned into a query string.
3. **`/get-resume`**: reads the values back from the URL query, renders them into `ResumeTemplate`, and offers a **Print** button that hands the template's DOM node to `react-to-print`.

Repeating sections (education, experience) are kept as arrays of rows in component state and serialized to a JSON string. That keeps the form's value shape flat (`Record<string, string>`), so one code path handles storage, the query string and rendering.

### Project structure

```
src/
├── pages/            # Next.js routes (index, resume-form, get-resume)
├── components/       # Form inputs, form sections, layout primitives
│   ├── Form/         # Owns form state and the IFormValues type
│   ├── ResumeTemplate/   # The printable resume
│   └── TemplateSections/ # One component per resume section
├── utils/            # localStorage and query-string helpers
├── styles/           # Tailwind entry point
└── __tests__/        # Component tests
```

## Key decisions

- **No backend.** Resume data is personal, and the app only has to turn a form into a document. Keeping everything client-side means no database, no auth, no privacy policy to maintain, and free static hosting on Vercel.
- **Print-to-PDF instead of a PDF library.** Generating PDFs with a library such as `@react-pdf/renderer` means re-implementing the layout in a separate primitive set. With `react-to-print`, the template is ordinary React + Tailwind, so the preview *is* the output and the browser's PDF engine does the rest.
- **Query string as the hand-off between pages.** Passing data through the URL keeps `/get-resume` stateless and lets a filled-in resume be reloaded or bookmarked. `localStorage` is kept separately so the form can be pre-filled.
- **Flat, string-only form model.** Serializing repeating sections to JSON strings means every field goes through the same storage and URL logic, at the cost of a `JSON.parse` in each section component.
- **Tailwind for styling.** Utility classes keep the template's print styles next to the markup, which makes the printed layout easy to adjust.
- **Pre-commit checks.** Husky + lint-staged run Prettier, ESLint and `jest --findRelatedTests` on staged files, so problems are caught before they reach CI.

## Known limitations

- Query values aren't URL-encoded, so characters such as `&` or `#` in a field can truncate the data on the resume page.
- Data is only saved and passed to the resume page when **every** field has a value. If any field is empty, nothing is stored and the preview is blank.
- There is one template for now; `/choose-template` is a placeholder.

## Continuous integration

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request: install with a frozen lockfile, lint, type-check, test, and build.

## License

[MIT](LICENSE)
