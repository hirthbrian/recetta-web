# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

This repo is recetta.app: the marketing homepage and legal pages for the Recetta iOS and Android
app. The app's own product record lives in the main repo at `apps/mobile/PRODUCT.md`; this copy
is the same product truth, with the platform set to web.

## Stack

Static HTML/CSS, no build step, served by GitHub Pages from `main` (CNAME `recetta.app`).
No CDN scripts; fonts self-hosted.

## Users

Home cooks who cook regularly and want their own cookbook: the recipes they actually make,
gathered from scattered websites and their own notes into one clean place on their phone. Two
moments matter: **collecting and organizing** (saving a recipe they found, filing it into a
category, editing it to how they really make it) and **cooking** (phone propped up in the
kitchen, following ingredients and steps, scaling servings).

## Product Purpose

Recetta is a personal recipe keeper. It lets a cook save recipes from any website, write their own,
organize them, and follow them step by step while cooking. Success is that a cook stops hunting
through browser tabs and screenshots and trusts Recetta as the one place their recipes live.

## Positioning

- **Private and local-first.** The app works fully with no account; recipes live on the phone in
  SQLite. An account is optional and only adds backup and sync across devices.
- **Simple and calm.** Deliberately fewer features than power tools like Paprika or Mela; quick to
  learn, nothing in the way of the recipe.
- **Free, no AI gimmicks.** Import reads the page's own structured recipe data (JSON-LD) and parses
  ingredients deterministically; no AI generation, no paywall.

## Operating Context

- Import: paste a link (or share one) → the API fetches the page and returns a draft → the cook
  reviews it in the editor before saving. Failures are explicit (not a recipe, unsupported link,
  page unreadable).
- Organization: user-made categories (a recipe can be in several) plus virtual "All recipes" and
  "Unsorted" (in no category); inline search on Home across names and ingredients; Search adds
  filter chips for total time, difficulty and diet.
- Cooking: recipe details with servings scaling, then a step-by-step mode (`RecipeSteps`) with
  steps and ingredients views.
- Editing: ingredients with quantity and unit (metric and imperial units), reorderable steps,
  section headings in both lists, optional cover photo from the library (resized to 1200px WebP).
  A collapsed "More details" area holds notes, prep / cook / total time, difficulty and
  diet tags (vegetarian, vegan, gluten-free, dairy-free); import fills what the page provides.
- Sharing: a recipe can be shared as text or PDF.
- Account: Sign in with Apple (iOS), Google, or a 6-digit email code; sync runs on launch, on
  foreground and shortly after edits, and works offline-first.
- Languages: English and French, both complete; every string goes through i18n.

## Capabilities and Constraints

- Expo / React Native, single native-stack navigator, bottom sheets for most secondary flows.
- Light, dark and system appearance; user-selectable theme and language.
- Signed-out use must never be degraded into a nag; sign-in is offered as backup and sync, not
  required.
- Sign-out and account deletion remove local data; copy must say so plainly before the action.
- Not built: import from an image/photo, recipe discovery or recommendations, favorites, meal
  planning, shopping lists, timers.
- An app older than the API's minimum version (`GET /v1/app/version`) is covered by a blocking
  "update Recetta" screen; a failed check never blocks.

## Brand Commitments

- Name: **Recetta**. App icon and logo exist (see Evidence).
- Voice (from current copy): plain, warm, honest, second person. Errors say what happened and what
  to do next ("Couldn't reach Recetta. Check your connection and try again."). Destructive
  confirmations state the consequence exactly.

## Evidence on Hand

- Logo: `logo.svg` here (from the app's `assets/logo.svg`). No product photography.
- Copy: `locales/en.json`, `locales/fr.json`.
- The app's design system (tokens in `apps/mobile/src/constants/` in the main repo: colors,
  spacing, radius, shadows; type in `src/components/ui/Typography.tsx`) is the visual source of
  truth for this site too.
- No app screenshots are used on the site (owner's decision, 2026-12-01).
- No testimonials, ratings, user counts or press. Do not invent any.
- No onboarding flow: first launch opens straight on Home, whose empty state does the
  introducing. The pre-redesign onboarding was removed.

## Product Principles

1. **The recipe is the interface.** Ingredients and steps come first; chrome, decoration and
   prompts stay out of their way.
2. **Yours, on your phone.** Everything works offline and signed out; never imply the cloud is
   required or hold data hostage to an account.
3. **Calm over clever.** Prefer one clear way to do a thing over options; add a feature only when a
   home cook would miss it.
4. **Honest import.** Show what was found, let the cook fix it, and say plainly when a page can't
   be read. No AI guesses passed off as the source.
5. **Usable mid-cook.** Cooking screens must work at arm's length with messy hands: large targets,
   readable type, no fiddly gestures.

## Accessibility & Inclusion

No formal standard set. Product-specific needs: cooking screens read at a distance and operated
with wet or floury hands; full English and French parity; respect system Dynamic Type, dark mode
and reduced motion.
