# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A multilingual Japanese language learning PWA for Japanese language schools with Brazilian students. Two user roles: **teacher** (creates/assigns AI-generated homework, manages students) and **student** (completes homework, chats with an AI tutor, studies flashcards). Supported UI languages: Japanese, English, Brazilian Portuguese.

The backend lives at `https://japanese-app-backend.onrender.com` (separate repo). This repo is frontend-only.

## No build step

This is vanilla HTML/CSS/JS — no npm, no bundler, no transpilation. There is no `package.json` at the project root. Open any `.html` file directly in a browser or serve from a static file server. The `icons/` subdirectory has its own `package.json` only for icon generation.

```bash
# Serve locally (any static server works)
npx serve .
# or
python3 -m http.server 8080
```

There are no lint or test commands. Correctness is verified by loading pages in a browser.

## Architecture

### JS loading order matters

Scripts are loaded via `<script>` tags in dependency order. All globals must be available before dependent scripts run:

```
config.js → api.js → auth.js → i18n.js → [tts.js, onboarding.js, flashcard.js, pronunciation.js] → student.js / teacher.js / admin.js
```

Every JS file exposes a single global object or function. There are no ES modules.

### Global singletons

| Global | File | Purpose |
|--------|------|---------|
| `CONFIG` | `js/config.js` | Frozen object with `API_BASE_URL` and `ENDPOINTS` |
| `API` | `js/api.js` | `request()` wrapper + auth token management + named API methods |
| `Auth` | `js/auth.js` | Login, register, logout, `requireAuth(role)` |
| `I18n` | `js/i18n.js` | `init()`, `load(lang)`, `t(key)` — loads from `locales/{lang}.json` |
| `TTS` | `js/tts.js` | Web Speech API wrapper: `speakJapanese(text)`, `speak(text, lang)` |
| `Flashcard` | `js/flashcard.js` | Spaced-repetition card session (SRS via backend) |
| `Pronunciation` | `js/pronunciation.js` | Speech recognition + backend judgment for pronunciation practice |
| `Onboarding` | `js/onboarding.js` | First-run 3-screen overlay (only shown once via localStorage) |

### Pages

| File | Role | Auth required |
|------|------|---------------|
| `index.html` | Marketing/landing page | No |
| `login.html` | Login + teacher registration tabs | No |
| `register-teacher.html` | Teacher sign-up | No |
| `register-student.html` | Student sign-up via teacher invite link | No |
| `student.html` | Student app (homework, chat, flashcards, progress, settings) | `student` role |
| `teacher.html` | Teacher dashboard (sidebar: dashboard, homework, students, billing) | `teacher` role |
| `admin.html` | Internal admin panel (manage teachers, subscriptions, token usage) | `teacher` role + admin flag |
| `manual-teacher.html` | Teacher user manual | No |

### Auth flow

`Auth.requireAuth(role)` is called at the top of each protected page's `DOMContentLoaded` handler. It reads from `localStorage` (`auth_token`, `auth_user`) and redirects to `login.html` if the token or role is wrong. `API.request()` attaches `Authorization: Bearer <token>` automatically and redirects to `login.html` on 401.

### i18n pattern

All user-visible strings in HTML use `data-i18n="key"` attributes. `I18n.load(lang)` fetches `locales/{lang}.json` and patches all matching elements. Runtime strings use `I18n.t('key')`. Language preference is persisted in `localStorage('preferred_lang')` and falls back to browser language detection (pt → en → ja).

### CSS design tokens

All colors, radii, and shadows are CSS custom properties defined in `css/common.css`. Use `var(--primary)`, `var(--success)`, `var(--danger)`, etc. rather than hardcoded values. `css/common.css` is global; `css/student.css` and `css/teacher.css` are page-specific.

### PWA

`sw.js` implements a cache-first strategy for static assets and network-first for `/api/*` routes (falling back to a 503 JSON response when offline). Update `CACHE_VERSION` in `sw.js` whenever static assets change to force cache invalidation.

## Key conventions

- **HTML escaping**: all user-supplied or API-sourced strings rendered into `innerHTML` must go through `escapeHtml()`. This function is defined locally in each page's JS file.
- **Button loading states**: disable the button and replace `innerHTML` with `<span class="loading-spinner"></span>` text while async work is in flight; restore on completion or error.
- **Error display**: use `var(--danger)` for error text injected into the DOM; never use `alert()` for errors (use `confirm()` only for destructive action confirmations).
- **XP awards**: call `addXP(amount)` (defined in `student.js`) after successful homework submission or correct flashcard answers.
- **API calls outside `api.js`**: file upload endpoints (`/api/transcribe-audio`, `/api/parse-pdf`) use `fetch` directly with `FormData` because they can't use `application/json`; they still attach the Bearer token manually via `API.getToken()`.

## Deployment

Hosted as a static site (Netlify-compatible). `_redirects` maps clean URLs (`/student`, `/teacher`, `/login`) to their `.html` counterparts. `_headers` sets security headers. No CI/CD configuration exists in this repo.
