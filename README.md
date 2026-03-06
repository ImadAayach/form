# 📄 Project README — Landing UI / Multi-Step Form Wizard

Replica of **ReclaimMyMoney Apply Flow**  
Reference: https://apply.reclaimmymoney.co.uk/claim/v6/agreement-finder

---

## 🏗️ Project Description

This project is a **modern, scalable, developer-friendly landing page + multi-step form UI**, built using:

- **Next.js + TypeScript**
- **TailwindCSS (100% utility-first workflow)**
- **Zod + React Hook Form** for validation
- **Zustand** for global state management
- **Axios** for API calls
- **Signature capture** (react-signature-canvas)
- **React-hot-toast** notifications
- **date-fns** for date utilities

The goal is to **replicate the UX and UI** of:

> https://apply.reclaimmymoney.co.uk/claim/v6/agreement-finder

Including the steps:

- `/step1`
- `/step2`
- `/step3`
- `/step4`
- `/thank-you`

Each step is a **separate page route**, powered by a shared global Zustand store and Zod validation.

---

## ✨ Guiding Principles

### ✔️ Modern Standards

- Fully typed with **TypeScript**
- Built on **Next.js**
- Clean and reusable React components
- Ready for **App Router** structure
- Accessible and semantic UI

### ✔️ Best Developer Experience

- Prettier + ESLint for consistent code style
- TailwindCSS for fast iteration
- Clear and predictable folder structure
- Simple dependency choices
- Easy onboarding for new developers

### ✔️ Simplicity

- Small, focused modules and components
- Minimal abstractions
- Single responsibility per component
- Avoid premature optimization

### ✔️ Flexibility

- UI layer can use **shadcn/ui** or **Headless UI**
- Zustand store is flat, predictable, and easy to grow
- Zod schemas are the single source of truth for validation
- Form logic is reusable across steps

---

## 🚀 Tech Stack Overview

| Feature       | Library / Approach     |
| ------------- | ---------------------- |
| Framework     | Next.js                |
| Language      | TypeScript             |
| Styling       | TailwindCSS            |
| Icons         | react-icons            |
| Forms         | react-hook-form        |
| Validation    | Zod                    |
| Global State  | Zustand                |
| API Calls     | Axios                  |
| Signature     | react-signature-canvas |
| Notifications | react-hot-toast        |
| Dates         | date-fns               |

---

## 📁 Project Structure

A suggested structure:

```txt
src/
  app/
    step1/
      page.tsx
    step2/
      page.tsx
    step3/
      page.tsx
    step4/
      page.tsx
    thank-you/
      page.tsx
    layout.tsx
    globals.css
  components/
    ui/              ← reusable shadcn or Headless UI components
    form/            ← input fields, form wrappers, field groups
    shared/          ← buttons, layout sections, headers, cards
  hooks/
    useFormSteps.ts  ← custom hooks for step logic
  store/
    formStore.ts     ← Zustand global form store
  lib/
    validation/      ← Zod schemas for each step
    api/             ← axios instances and API helpers
    utils/           ← date-fns wrappers and helpers
```

This separates concerns:

- **app/**: routing and page-level components
- **components/**: presentational and layout components
- **store/**: global form state
- **lib/**: core utilities, validation, and API logic
- **hooks/**: custom hooks for navigation and form step logic

---

## 🎨 TailwindCSS Strategy (100% Utility-First)

All UI is built with **TailwindCSS** using utility classes.

Guidelines:

- Use Tailwind utility classes directly in JSX.
- Use component-level composition instead of custom global CSS.
- Use responsive utilities (`sm:`, `md:`, `lg:`) to match the reference design.
- Use consistent spacing, typography, and color tokens.
- Create higher-level UI components (buttons, inputs, cards) that wrap Tailwind classes.

Example concept (inside components, not shown here):

- Primary button component encapsulates Tailwind classes.
- Form input component combines `label`, `input`, `error` rendering with Tailwind.
- Shared layout wrappers define consistent max-width, padding, and background.

---

## 🧩 Multi-Step Form Architecture

The user flow is:

```txt
/step1 → /step2 → /step3 → /step4 → /thank-you
```

### Core Ideas

- Each step is its **own page**, responsible for:
  - Rendering fields relevant to that step.
  - Handling local form validation.
  - Updating the global Zustand store on submit.
  - Navigating to the next/previous step.
- All data is stored in a **single global form store** (Zustand).
- Validation is done with **Zod**, integrated via **react-hook-form**.

---

## 🧠 Global State (Zustand)

Use Zustand to store all multi-step form data and potentially the current step.

Conceptual responsibilities:

- A `data` object containing all fields across all steps.
- An `update` function to merge new values.
- Optional `reset` or `clear` function after successful submission.

All pages can access and update the same store, avoiding prop drilling and ensuring continuity between steps.

---

## 📝 Validation (Zod + React Hook Form)

Each step has its own Zod schema, matching the fields in that step.

Patterns:

- Define schemas in `src/lib/validation/stepXSchema.ts`.
- Import the relevant schema into each step page.
- Use `zodResolver` with `react-hook-form` to bind form and validation.
- Combine step schemas into a final full-schema if needed for final submission validation.

Benefits:

- Strong type-safety.
- Single source of truth for field requirements.
- Easy adjustments to business rules without touching multiple components.

---

## 🧰 API Layer (Axios)

API calls are made through a configured Axios instance.

Concept:

- Create a base Axios instance with `baseURL` and common headers.
- Expose helper functions like `submitForm(data)` in `lib/api`.
- Use async/await in pages or server actions to handle submission.
- Handle error states with `react-hot-toast` and/or inline messages.

---

## 🖋️ Signature Capture

On the final or near-final step, capture a user’s signature using **react-signature-canvas**.

Usage pattern:

- Render the signature canvas component.
- Provide options to clear and confirm signature.
- Save the resulting data (e.g., as a base64 string) into the Zustand store for submission.

---

## 🔔 Notifications (react-hot-toast)

Notifications are used for:

- Successful saves/submissions.
- Validation or network errors.
- Informational messages (e.g., “Draft saved”).

Patterns:

- Initialize `<Toaster />` at the root level (layout).
- Trigger `toast.success` or `toast.error` inside handlers like submit.

---

## 📅 Date Utilities (date-fns)

Use **date-fns** for:

- Formatting dates for display.
- Parsing and manipulating date values.
- Handling age checks, eligibility windows, and related logic.

All date-related logic should be wrapped in small helper functions in `lib/utils` for reuse.

---

## 🛠️ Icons (react-icons)

Icons should be imported from **react-icons** consistently.

Guidelines:

- Centralize icon selection and variants where needed.
- Keep icon usage minimal and purposeful.
- Use consistent sizes, colors, and alignment with Tailwind utilities.

---

## 🧪 Setup & Scripts

Expected scripts (defined in `package.json`):

- `dev` — start development server.
- `build` — build for production.
- `start` — start production server.
- `lint` — run ESLint.
- `format` — run Prettier to format code.

Development flow:

1. Install dependencies with `pnpm install`.
2. Start development with `pnpm dev`.
3. Use `pnpm lint` and `pnpm format` to maintain code quality.

---

## 🎯 Goals of This Setup

- **Replicate the reference flow** (ReclaimMyMoney) with a modern stack.
- Provide a **clean, scalable architecture**.
- Maintain **simplicity** and **clarity** for all components and pages.
- Ensure **best developer experience** with predictable patterns.
- Allow the project to grow with new steps, fields, and logic.

---

## ✅ Summary

This project combines:

- A multi-step form wizard with a landing page.
- A modern, fully-typed React/Next.js stack.
- Utility-first styling via TailwindCSS.
- Robust validation with Zod.
- Lightweight global state via Zustand.
- A thoughtfully structured architecture focused on:
  - **Modern standards**
  - **Best developer experience**
  - **Simplicity**
  - **Flexibility**

This README should serve as the source of truth for how the project is structured and how new pages, steps, or components should be added.
