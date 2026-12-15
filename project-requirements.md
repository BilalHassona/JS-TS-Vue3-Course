# Vue 3 + TypeScript Project: Requirements

In this project, you build a single-page web app with Vue 3, TypeScript, Pinia and Vue Router, on a topic you choose. The app keeps its data on the main backend, adds data from an external API, and updates live over a WebSocket. An example project will show one way to meet these requirements.

Everything in sections 1–6 is required, and the extra requirements in section 7 are optional. Each requirement has an ID such as A3, so that your README can point to where you met it (D2).

## Contents

- [1. Rules](#1-rules)
- [2. App requirements](#2-app-requirements)
- [3. Tech stack and setup](#3-tech-stack-and-setup)
- [4. Code contents and structure](#4-code-contents-and-structure)
- [5. Code quality](#5-code-quality)
- [6. Project submission](#6-project-submission)
- [7. Extra (optional) requirements](#7-extra-optional-requirements)
- [8. Grading](#8-grading)

## 1. Rules

1. Pick a topic if you haven't done it already in our classes and send it to me via email. I am noting each project idea already.
2. You work on the project alone, not in a team.
3. You may use AI tools to learn, e.g., to have a concept explained, but you must write all of your project's code yourself, not an AI tool. The only exception is what you reuse from the example project, such as the main backend (T6).

## 2. App requirements

1. **F1 Manage items.** The app manages at least one kind of item (e.g., trips) stored on the main backend. Users can list, view, create, edit and delete items.
2. **F2 Search, filter or sort.** Users can search, filter or sort the list of items.
3. **F3 Data from an external API.** The app shows data from a public API of your choice, connected to your items (e.g., the weather at a trip's destination), not on a separate, unrelated page. The API must work from the browser: it uses HTTPS and allows requests from other websites (CORS). Prefer APIs without a key. If yours needs a free key, put it in `.env.local`, not in your code (Q3).
4. **F4 Live updates.** At least one feature updates live over the WebSocket relay (T6), without reloading the page: after a change, your app sends a message, and the other open browsers react to it. Examples: changes by other users appear right away, a chat, notifications, or likes and votes that update live. The app shows when the connection is lost.
5. **F5 Forms with validation.** At least one form (e.g., for creating and editing items) checks the input in the browser and shows a message next to each invalid field. The submit button is disabled while saving, or when the form is invalid, and errors from the server appear in the form.
6. **F6 Loading, empty and error states.** Every view that loads data shows when it's loading, when there's nothing to show, and when something went wrong, in words the user understands. No error is silently ignored, and the console shows no unhandled promise rejections.
7. **F7 Remember something.** At least one piece of state survives a page reload, saved in localStorage (e.g., favorites, the theme, filters or a form draft). The app checks the stored value when it reads it.

## 3. Tech stack and setup

- **T1 Vue 3 with the Composition API.** Every component uses `<script setup lang="ts">`, and none uses the Options API. In the Vue docs, set the API preference to Composition ([Vue – API Styles](https://vuejs.org/guide/introduction.html#api-styles)).
- **T2 Created with create-vue.** Start with `npm create vue@latest`, answer yes to TypeScript, and select Router, Pinia, Linter and Prettier (add Vitest only for the extra requirement B1). This sets up Vite, Vue Router, Pinia, ESLint and Prettier for you.
- **T3 Strict TypeScript.** Keep the strict settings that `npm create vue@latest` sets up (`strict`, `noUncheckedIndexedAccess`). Add `"lib": ["ES2024", "DOM", "DOM.Iterable"]` to `compilerOptions` in `tsconfig.app.json`. Without it, newer methods such as `toSorted()` and `Object.groupBy()` from Part 2 cause error TS2550.
- **T4 Runs from your zip file.** An `.nvmrc` file names the Node.js version (e.g., `24`). After unzipping, `nvm use` and `npm ci`, the app runs with `npm run server` and `npm run dev` in two terminals.
- **T5 Allowed libraries.** For HTTP requests, use `fetch` or axios. For live updates, use the browser's `WebSocket`, not a wrapper such as Socket.IO. For styles, use plain CSS or SCSS (install the `sass` package), not a CSS framework or component library. The only other libraries you may add are VueUse, whose composables don't count toward A3, day.js for dates (A7), a library such as DOMPurify to sanitize HTML for `v-html` (Q4), and json-server and `ws` for the main backend (T6).
- **T6 Main backend.** Copy the `server/` folder and the `server` script in `package.json` from the example project. Don't change the server code; it doesn't count toward any requirement. `npm run server` starts two servers on your computer:
  - [json-server](https://github.com/typicode/json-server) gives you a REST API for the data in `server/db.json`, without any server code. Replace that file with your own data: each top-level array becomes a collection, e.g., `"trips": […]` gives `GET /trips`, `GET /trips/:id`, `POST /trips`, `PUT /trips/:id`, `PATCH /trips/:id` and `DELETE /trips/:id`. IDs are strings, and json-server creates them for new items. It can also filter, sort and paginate through query parameters.
  - The WebSocket relay (`server/ws-relay.js`) forwards every message one browser sends to all the other open browsers. It doesn't store or change messages, so your app decides which messages exist and when to send them (F4).

## 4. Code contents and structure

These are minimums. Code from the example project or from a library (e.g., a VueUse composable) doesn't count toward them; what counts is code you wrote for your topic. You may reuse the setup, configs and helpers of the example project.

- **A1 At least 4 components** of your own in `src/components/`, not counting `App.vue` and the views. Each has one clear purpose and does more than wrap one HTML element. Props and events are typed with `defineProps<…>()` and `defineEmits<…>()`. Among them:
  - one has a slot (e.g., a header, title bar, card or a notification dialog)
  - one is used in at least two places
- **A2 At least 2 routes** in `src/router/`, each showing a view from `src/views/`, plus a "not found" page for unknown URLs. They include:
  - a route with a parameter (e.g., `/trips/:id`)
  - at least one navigation guard (e.g., "you have unsaved changes" when leaving a form)
  - views that load on demand (`component: () => import('…')`), for all views except the start page
- **A3 At least 1 composable** (a `useXxx` function in `src/composables/`) with reusable logic built on Vue's reactivity (for example `ref`, `computed`, `watch`, lifecycle hooks). The composable is used by a component and must use generic types, e.g., `useLocalStorage<T>()` or `useRequest<T>()`.
- **A4 At least 1 custom directive** in `src/directives/` that works with the DOM in a way a template can't, e.g., `v-focus`, `v-click-outside`. It is typed (`Directive<HTMLElement, …>`) and removes its event listeners or observers in its `unmounted` hook. A directive that only sets a class or a style doesn't count; use a binding for that.
- **A5 At least 2 services** in `src/services/`: plain TypeScript modules, at least one for the main backend and one for the external API. The WebSocket connection also lives in a service. Only services talk to servers: components, composables and stores call service functions instead of `fetch` or axios. The services:
  - read server addresses from environment variables (e.g., `import.meta.env.VITE_API_URL` and `VITE_WS_URL`), all listed in an `.env.example` file
  - check data from the external API at runtime with a type guard before turning it into your own model
  - let other code send WebSocket messages and subscribe to them, and check each incoming message with a type guard before passing it on
- **A6 At least 2 Pinia stores** in `src/stores/`, written as setup stores (`defineStore('trips', () => { … })`) with state (`ref`), getters (`computed`) and actions (functions). Stores hold the state that several components share; state that only one component needs stays in that component. At least one store is updated by WebSocket messages.
- **A7 At least 2 model files** in `src/models/` with the types of your data. Everything that comes from outside the app (API responses, WebSocket messages, localStorage) has a type, and nothing is `any`, except where Q2 allows it. In particular:
  - always split models into a frontend type and a DTO (backend) type (suffix the type with `Dto`), and convert between the two in a service (e.g., a date string to a day.js object)
  - WebSocket messages are also typed
  - types are derived, not copied (unless derivation becomes too verbose), e.g., `type NewTrip = Omit<Trip, 'id'>` for the create form

Suggested project structure:

```text
src/
├── components/   reusable components (A1)
├── composables/  useXxx functions (A3)
├── directives/   custom directives (A4)
├── models/       types for your data (A7)
├── router/       routes and guards (A2)
├── services/     main backend, external API, WebSocket (A5)
├── stores/       Pinia stores (A6)
└── views/        one component per page (A2)
```

## 5. Code quality

Your code should be simple, maintainable, extendable and clean.

For code quality you get up to 8 points.

- **Q1 The checks pass.** `npm run build` and `npm run lint` finish without errors. `npm run build` also checks the types with `vue-tsc`, because [Vite alone doesn't check types](https://vite.dev/guide/features.html#transpile-only).
- **Q2 No ways around the type checker.** No `any` (except well-justified usages) and no `@ts-ignore`; the generated ESLint setup already reports both. For a well-justified `any`, turn the check off for that line with `// eslint-disable-next-line @typescript-eslint/no-explicit-any` and add a comment that says why. Use `as` only where you can't narrow the type, with a comment that says why.
- **Q3 No secrets in the code.** Local settings, such as an API key, go in `.env.local`, not in your source files. The code of a frontend is public, so it must never contain a secret key.
- **Q4 No `v-html` with data from users or APIs**, because that allows cross-site scripting ([Vue – Security](https://vuejs.org/guide/best-practices/security.html#html-injection)). If it's well-justified, sanitize the data first with a library such as DOMPurify.
- **Q5 Clean up.** WebSocket connections, event listeners, timers and observers are closed or removed when they're no longer needed, e.g., when a component unmounts. No memory leaks.

## 6. Project submission

- **D1** Your code as a `.zip` file, uploaded to Moodle. It includes `package-lock.json` but not the `node_modules` folder.
- **D2** A `README.md` that says your full name and student ID (indeks), what the app does (with at least one screenshot), how to run it (Node.js version, setup steps, environment variables) and which external API it uses. It also has a table with every requirement ID from sections 2–5, plus the extra requirements from section 7 that you did, and the files where you met them. You are allowed to generate some parts of README with AI.
- **D3** A live demo: show your app to me during our classes. I will also ask you to explain parts of your code.

## 7. Extra (optional) requirements

For implementing each optional requirement you get 4 points (total 12 extra points):

- **B1** Unit tests with Vitest for a store, a composable or a service (concept 13.4).
- **B2** Pagination or infinite scrolling.
- **B3** A dark mode that the app remembers (see F7).

## 8. Grading

Max possible: 50 points (+ max. 12 additional points for extra requirements)

- 0-27 points = 2
- 28-36 points = 3
- 37-43 points = 4
- 44-50 points = 5

1. Requirements: Up to 42 points
2. Code quality: Up to 8 points
3. Extra (optional) requirements: Up to 12 points (4 points for each of the 3 extra requirements)
