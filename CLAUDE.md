# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

A freshly generated Angular 22 CLI app (`movie-finder`). No movie features exist yet: `src/app/app.html` is still the CLI placeholder page, and `app.routes.ts` has no routes.

## Commands

- `npm start` (`ng serve`): dev server at http://localhost:4200, development configuration by default
- `npm run build` (`ng build`): production build into `dist/`. Enforces budgets of 500kB warning / 1MB error for the initial bundle and 4kB / 8kB per component stylesheet
- `npm run watch`: development build in watch mode
- `npm test` (`ng test`): unit tests with **Vitest** (via `@angular/build:unit-test`, jsdom environment), not Karma/Jasmine
  - One file: `ng test --include src/app/app.spec.ts`
  - Filter by test name: `ng test --filter "should create"`
  - Run once without watching: `ng test --watch=false`
- `ng generate component <name>`: scaffolds components with `.sass` styles (set in `angular.json` schematics)
- Formatting: Prettier (`npx prettier --write .`), printWidth 100, single quotes, Angular parser for `.html`. No linter is configured.

## Architecture and conventions

- Standalone, zoneless-style modern Angular: no NgModules. `src/main.ts` bootstraps `App` with `appConfig` (`src/app/app.config.ts`), which holds the app-wide providers (router, global error listeners). Add new providers such as `provideHttpClient()` there.
- Uses the newer CLI file naming: component files are `app.ts` / `app.html` / `app.sass` / `app.spec.ts` (no `.component` suffix), and the root class is `App`, not `AppComponent`.
- State uses signals (`signal(...)`). Templates use the built-in control flow (`@for`, `@if`), not `*ngFor` / `*ngIf`.
- Styles use **indented Sass syntax** (`.sass`, not `.scss`), including for inline component styles. Global styles are in `src/styles.sass`, and static assets are served from `public/`.
- Component selector prefix: `app`.
- `tsconfig.json` sets extra checks (`noPropertyAccessFromIndexSignature`, `noImplicitOverride`, `noImplicitReturns`) and Angular `strictInjectionParameters` / `strictInputAccessModifiers`.
- `src/app/app.spec.ts` asserts that the placeholder `<h1>` contains "Hello, movie-finder". Update or remove that test when the placeholder template is replaced.
