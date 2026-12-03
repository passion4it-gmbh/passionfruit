# passionfruit

## 1. Project

**This repo is the passionfruit template itself, not a site built from it.** passionfruit is a template that turns Claude Code into a web developer for non-technical users: they describe what they want, Claude builds it.

The "Greenleaf Digital" branding, the blog posts, the team members, the services copy — all of that is **fixture content** that downstream consumers replace via `/onboard` and `/brand`. Treat it as example data, not customer content. When evaluating changes, ask "does this improve the template?", not "does Greenleaf need this?"

## 2. Self-improvement rule

**Claude must keep CLAUDE.md, STYLE_GUIDE.md, and CONTRIBUTING.md in sync with reality.** Update these files when:

- The user establishes a preference ("always use rounded buttons" → add to STYLE_GUIDE.md button section)
- A new content collection is added → document its schema, paths, and workflow in CONTRIBUTING.md
- A recurring issue is fixed → add to the quality checklist so it doesn't happen again
- A new component pattern emerges → document it in STYLE_GUIDE.md
- Routing changes → update the routing section below
- New commands are added → update the commands table
- A new component is added → create a sidecar `.md` next to it (the build fails without one)

This is not optional. These files are the project's memory. If they drift from reality, future sessions will produce wrong code.

## 3. First-time setup (downstream users only)

**This section is for users who created a repo from the template, not for template maintainers.** If the site still shows "Greenleaf Digital", run `/onboard` to personalize it for your business. After onboarding, run `/brand` to replace the placeholder favicon and social sharing image with your own logo. In the template source repo itself, the Greenleaf fixtures stay — they're the example data shipped to new users.

**If a user says `/onboard` "doesn't work":** they are likely in the Claude Desktop _chat_ app, where repo skills and slash commands don't exist. Point them to a Claude Code surface — [claude.ai/code](https://code.claude.com/docs/en/claude-code-on-the-web) (no install), the **Code** tab of the [desktop app](https://code.claude.com/docs/en/desktop), the CLI, or an IDE extension. In any of those, plain language works too: "set this site up for my business" triggers onboarding without the slash command.

## 4. Tech stack

| Tool            | Version / notes                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------ |
| Node            | 26 LTS in `.nvmrc`; `engines` floor stays 22.23.4 because cloud sessions ship Node 22            |
| Astro           | 7, static output                                                                                 |
| Markdown        | Sätteri (Astro 7's native engine); external links handled by a hast plugin in `astro.config.mjs` |
| Tailwind        | v4 via `@tailwindcss/vite` (theme in `src/styles/global.css` `@theme` block)                     |
| TypeScript      | strict — no `any`, ever                                                                          |
| Package manager | pnpm                                                                                             |
| Icons           | `@lucide/astro` (no emojis)                                                                      |
| Consent         | vanilla-cookieconsent                                                                            |
| Analytics       | PostHog (EU instance, env-var-gated)                                                             |
| Font            | Inter Variable (self-hosted via `@fontsource-variable/inter`)                                    |
| React           | Dependency present; only use when interactivity genuinely demands it                             |

## 5. Bilingual rule

**Hard rule: every page and every collection entry must exist in both DE and EN.**

- Pairing is via `translationKey` frontmatter field — same value across both locale files.
- `scripts/check-bilingual.mjs` runs as `prebuild` and exits 1 if any entry is monolingual.
- Never commit a single-locale entry. Always update both DE and EN in the same commit.

## 6. Content workflows

See CONTRIBUTING.md for full details. Summary:

**Blog post:** `src/content/blog/{de,en}/<slug>.md` — needs translationKey, title, description, publishedAt, author, tags.

**Team member:** `src/content/team/{de,en}/<slug>.md` — needs translationKey, name, role, displayOrder.

**Page:** `src/content/pages/{de,en}/<slug>.md` — needs translationKey, title, description. Also update `src/lib/page-registry.ts`.

**Event:** `src/content/events/{de,en}/<slug>.md` — needs translationKey, title, summary, startsAt, category, location. Routed under `/veranstaltungen/<slug>/` (DE) and `/en/events/<slug>/` (EN). Index page at `events-index` registry key.

**Job posting:** `src/content/careers/{de,en}/<slug>.md` — needs translationKey, title, location, employmentType, applyUrl, summary, postedAt. Routed under `/karriere/<slug>/` (DE) and `/en/careers/<slug>/` (EN). Index at `careers-index`.

**Case study:** `src/content/caseStudies/{de,en}/<slug>.md` — needs translationKey, personName, personRole, clientName, category, quote, portraitImage. Routed under `/referenzen/<slug>/` (DE) and `/en/case-studies/<slug>/` (EN). Index at `case-studies-index`.

**Translations:** Always update both `src/i18n/de.json` and `src/i18n/en.json` in lockstep. Nested key structure, accessed via `t('section.key')`.

## 7. Component conventions

- Prefer Astro components over React.
- Translation strings via `useTranslations(locale)` from `~/i18n`. Always update both `de.json` and `en.json` in lockstep.
- Every component has a sidecar `.md` (same name, sibling file). See `src/components/CLAUDE.md` for the catalog and `docs/superpowers/specs/2026-05-28-component-sidecar-docs-design.md` for the required frontmatter and section template.
- Visual rules — tokens, icons, images, hex/emoji bans — live in `STYLE_GUIDE.md`. The `passionfruit-design` skill auto-loads it on `.astro` / `.css` edits.

## 8. Styling

Style and pattern guidance lives in `STYLE_GUIDE.md` — colors, typography, buttons, cards, layout, animations, dark sections, accessibility, icons, social proof, media embeds. See the **Decision Shortcuts** cheat sheet at the bottom for quick lookups (CTA, color, font size, card, embed, icon, third-party host, animation).

## 9. Analytics and consent

`vanilla-cookieconsent` dispatches `passionfruit:consent-changed` events. Both analytics providers listen for that event and load on demand once `window.hasAnalyticsConsent()` returns true. Both are env-var-gated and no-op when their key is absent.

**PostHog (EU)** — `PUBLIC_POSTHOG_API_KEY`, `PUBLIC_POSTHOG_HOST` (defaults to `https://eu.i.posthog.com` — ingest endpoint), `PUBLIC_POSTHOG_UI_HOST` (defaults to `https://eu.posthog.com` — dashboard for toolbar/heatmap links).

**Google Analytics 4** — `PUBLIC_GA_MEASUREMENT_ID` (format `G-XXXXXXXXXX`). Uses Consent Mode v2 with `analytics_storage: granted` only after the user accepts; ad cookies stay denied. IP anonymization on.

**Withdrawing consent** stops the trackers, not just the consent state: PostHog opts out, GA4 is disabled, and both remove their stored data. Both use host-only cookies because `CookieConsent`'s autoclear can't reach a parent domain. To test consent changes, use a real subdomain (`--host-resolver-rules` in Chromium), since `127.0.0.1` can't show parent-domain cookies.

You can run either, both, or neither. Most users want GA4 (familiar dashboard); PostHog is for those who want session replay, funnels, and feature flags.

**Google Tag Manager** — `PUBLIC_GTM_CONTAINER_ID` (format `GTM-XXXXXXX`). Use this instead of GA4 direct when you need a tag-management layer (e.g. multiple tracking pixels, custom event triggers, A/B testing tools). Loads the GTM container only after analytics consent is granted; uses Consent Mode v2 with `analytics_storage` granted on consent and all ad\_\* signals permanently denied (passionfruit has no marketing category). GTM, GA4, and PostHog are all independent — each is env-var gated, so any combination works.

### Contact form delivery

Three tiers, selected by `PUBLIC_FORM_ENDPOINT` at build time:

- **Unset (default)** — form submission opens a pre-filled `mailto:`. Zero config; no server required.
- **`/api/contact`** — POSTs to the bundled Cloudflare Pages Function (`functions/api/contact.ts`), which validates the payload, verifies Turnstile (when `PUBLIC_TURNSTILE_SITE_KEY` is set), and delivers via Brevo transactional email.
- **Any other URL** — POSTs `{ name, email, message, honeypot, turnstileToken }` JSON to that URL; use for BYO external form services.

**Credentials are Cloudflare secrets, never `PUBLIC_*`.** Set these in Cloudflare Pages → Settings → Environment variables → Add secret: `CONTACT_RECIPIENT` (delivery inbox), `CONTACT_SENDER` (Brevo-verified From: address), `BREVO_API_KEY`, `TURNSTILE_SECRET_KEY`. Never commit them to `.env`.

**Displayed email ≠ delivery recipient.** `contact.info.email` (i18n fixture in `de.json` / `en.json`) is what visitors see and what the mailto fallback uses. `CONTACT_RECIPIENT` is where Brevo actually sends mail — they are independent and can differ.

**Turnstile CSP host:** `challenges.cloudflare.com` — already present in `public/_headers`. Run `/deploy` for automated wiring of all secrets and env vars (Step 9).

## 10. Routing

- URL scheme: **apex-locale** — DE at root (`/`), EN under `/en/`.
- Localized slugs: `/leistungen` (DE) ↔ `/en/services` (EN).
- Single source of truth: `src/lib/page-registry.ts` — `PAGES` array maps `PageKey` to `{ de, en }` slug pairs.
- Catch-all route: `src/pages/[...path].astro`.
- Home pages: `src/pages/index.astro` (DE), `src/pages/en/index.astro` (EN).

## 11. Quality checklist

Before committing:

- [ ] `pnpm build` passes (runs lint, typecheck, bilingual check)
- [ ] Both DE and EN locales render correctly
- [ ] No `any` in TypeScript
- [ ] Mobile layout intact at 375px
- [ ] No hex literals in components
- [ ] No brand/fixture literals in code — name/URL/logo come from `t('site.name')` + `Astro.site` (the `check-fixtures` gate enforces this)
- [ ] New collection entries have `translationKey` in both locales
- [ ] New i18n strings added to both `de.json` and `en.json`
- [ ] German quotes are typed as literal `„…“` — a straight closing `"` renders as `”`
- [ ] `--color-accent` reaches 4.5:1 on white (`scripts/check-accent-contrast.mjs` enforces this)
- [ ] Changes align with STYLE_GUIDE.md
- [ ] New components have a sidecar `.md`
- [ ] Skills never invent business facts, commit placeholder text, or ask users to paste secrets into chat

## 12. Image generation

### Social sharing (OG) image — `pnpm generate-og`

Produces the site's bilingual OG sharing image from project data (no API key, runs in <1 second). Inputs are auto-discovered: `site.name` + `site.tagline` from `src/i18n/{de,en}.json`, accent color from `src/styles/global.css`, logo from `public/favicon.svg`. Optional: drop a photo at `src/assets/og/bg.png` and it gets composited full-cover behind the text (with a left-anchored scrim for legibility). Outputs land at `public/og-default-de.png` and `public/og-default-en.png` (1200×630). `BaseLayout` picks the locale-specific file per page.

```bash
pnpm generate-og              # regenerate both locales
pnpm generate-og --lang de    # only DE
pnpm generate-og --lang en    # only EN
```

Re-run after `/onboard` (which changes i18n strings) or when the favicon / accent color / `src/assets/og/bg.png` changes. For an art-directed AI alternative that skips the Satori template entirely, use `pnpm generate-image` (below) targeting `public/og-default-{de,en}.png` directly.

### Content images — `pnpm generate-image`

Generate hero / background / decorative images using GPT Image models:

```bash
pnpm generate-image "your prompt here" -o src/assets/blog/my-image.png
```

**Requires `OPENAI_API_KEY` in `.env`.** The user must provide their own OpenAI API key. If the key is missing, the script will error with a clear message — prompt the user to add it.

Options: `--size` (1536x1024 for landscapes, 1024x1536 for portraits), `--quality high`, `--background transparent` (png/webp only, not gpt-image-2), `--format` (png/jpeg/webp).

**Prompt guidelines for good results:**

- Be specific about composition, lighting, and mood
- Reference a visual style ("editorial photography", "Kinfolk magazine", "minimal tech aesthetic")
- Specify colors to match brand tokens (accent: #6265f0, dark: #1a1a2e)
- Always end with "No text, no logos" unless text is wanted
- Use `--size 1536x1024` for hero/banner images, `1024x1024` for square thumbnails

## 13. Quality tooling

**Commit hooks** (lefthook): pre-commit runs lint-staged (ESLint, Prettier, cspell on changed files) + bilingual check. Commit-msg runs commitlint (conventional commits: `feat:`, `fix:`, `chore:`, `docs:`).

**Spell checker** (cspell): checks all markdown content in `src/content/`. German + English dictionaries loaded. Add unknown words to `project-words.txt`.

**Link checker** (linkinator): runs against built `dist/` output after `astro build`. Catches broken internal links — pages referenced in nav or content that don't exist. Runs in CI after build.

**Alt text** enforcement: `jsx-a11y/alt-text` is set to `error` (not warn) in the a11y ESLint config. Missing alt text on images blocks the build.

**Accent contrast gate** (`scripts/check-accent-contrast.mjs`, runs as `prebuild`): fails the build if `--color-accent` is under 4.5:1 on white, the ratio shared by white-on-accent buttons and accent-colored text, and prints the nearest passing shade. Tested in `scripts/check-accent-contrast.test.mjs`.

**Fixture-brand gate** (`scripts/check-fixtures.mjs`, runs as `prebuild`): fails the build if the fixture brand ("Greenleaf") is hardcoded into shipped code (`.astro`/`.ts`/`.tsx`/`.js`/`.mjs`/`.css` under `src/`). Brand identity must come from the `site.name` i18n string + `Astro.site`, never literals — this keeps the template/instance seam clean so `/onboard` only edits content + i18n, never component or library code. Replaceable fixtures (`src/content`, `src/i18n`, `src/data`) and the dev-only `src/pages/design-floor` showcase are exempt. Tested in `scripts/check-fixtures.test.mjs`.

## 14. Deployment

**Default host: Cloudflare Pages** (free, fast, automatic HTTPS). Run `/deploy` to set it up.

**How it deploys:** connect the GitHub repo in Cloudflare (Git integration). Cloudflare builds with `pnpm build`, publishes `dist`, and adds a preview link to each pull request. No API tokens or GitHub secrets are needed.

**GitHub Actions alternative:** `.github/workflows/deploy.yml` stays skipped unless `CLOUDFLARE_PROJECT_NAME` (variable), `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (secrets) are set, which keeps the template green out of the box. Don't use both, or the site deploys twice.

**Site URL:** Update `site` in `astro.config.mjs` after deployment. This affects canonical URLs, sitemap, and OG meta tags.

**Security headers + caching** live in `public/_headers` (Cloudflare Pages auto-picks this up). Includes HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and long-cache rules for `/_astro/*`. HTML pages get `max-age=60, must-revalidate` — short enough that copy edits propagate within a minute, long enough to skip the revalidation round-trip on back/forward navigation. The CSP is scoped to what's actually used (PostHog + GA4 + `challenges.cloudflare.com` for Turnstile); **if you add a new third-party script, iframe, or asset host, update the CSP or it will be blocked silently in the browser console.**

**CSP violation reporting** is opt-in: when `PUBLIC_POSTHOG_API_KEY` is set at build time, `scripts/postbuild-headers.mjs` injects `Reporting-Endpoints` + `report-uri`/`report-to` directives pointing at PostHog's `/report/` ingest. Violations show up in the PostHog dashboard under Reports. The script is a no-op without the key, so forks ship safely with reporting disabled. The reporting URL is tagged `v=1` — bump in the script when materially changing the CSP so historical noise doesn't drown out fresh regressions.

## 15. Git workflow

**Never push directly to `main`.** Every change goes through a pull request, even if it's just you.

**The flow:**

1. Create a branch: `git checkout -b feat/<short-name>`
2. Make changes, commit (commitlint enforces conventional commits: `feat:`, `fix:`, `chore:`, `docs:`)
3. Push: `git push -u origin feat/<short-name>`
4. Open a PR: `gh pr create --fill` (or via GitHub UI)
5. Wait for CI to pass and Cloudflare to deploy a preview — the preview URL appears on the PR
6. Review the live preview (visit the URL from the PR comment)
7. **Squash merge** when approved — this keeps `main` history linear and readable
8. Merging to `main` automatically triggers a production deploy

**Why squash merge:** WIP commits ("fix typo", "address review") shouldn't pollute `main`. One PR = one logical change = one commit. The PR description becomes the commit message.

**Repo settings to enable on GitHub:**

- Settings → General → Pull Requests:
  - ✅ Allow squash merging — default to "Pull request title and description"
  - ❌ Allow merge commits
  - ❌ Allow rebase merging
  - ✅ Automatically delete head branches
- Settings → Branches → Add branch protection rule for `main`:
  - ✅ Require a pull request before merging
  - ✅ Require status checks to pass (CI workflow)
  - ✅ Require linear history

**Preview deployments:** Every PR gets a unique preview URL like `https://<branch-name>.<project>.pages.dev`, updated on every push to the branch.

## 16. Commands

| Command                                  | Purpose                                                                                       |
| ---------------------------------------- | --------------------------------------------------------------------------------------------- |
| `pnpm dev`                               | Local dev server                                                                              |
| `pnpm build`                             | Production build (sync + lint + typecheck + astro build)                                      |
| `pnpm preview`                           | Preview built output                                                                          |
| `pnpm typecheck`                         | `astro check` + `tsc --noEmit`                                                                |
| `pnpm lint`                              | ESLint + Prettier with autofix                                                                |
| `pnpm lint:a11y`                         | Accessibility lint (alt-text = error, rest = warn)                                            |
| `pnpm test`                              | Bilingual + og-generator unit tests                                                           |
| `pnpm check:spelling`                    | Spell check content markdown (DE + EN)                                                        |
| `pnpm check:links`                       | Broken link check on built output                                                             |
| `pnpm check:all`                         | Spelling + a11y + build + link check (full CI locally)                                        |
| `pnpm generate-og`                       | Regenerate localized OG sharing images from project data                                      |
| `pnpm generate-image`                    | Generate images via GPT Image (needs `OPENAI_API_KEY`)                                        |
| `pnpm sync:component-catalog`            | Regenerate the component catalog block in `src/components/CLAUDE.md` from sidecar frontmatter |
| `/passionfruit:create-passionfruit-site` | Bootstrap a new passionfruit site from outside the template (plugin-only path)                |
| `/onboard`                               | Personalize a fresh template for a new business or migrate an existing site                   |
| `/brand`                                 | Replace placeholder favicon and OG image with your own                                        |
| `/deploy`                                | Interactive Cloudflare Pages deployment setup                                                 |
| `/new-post`                              | Scaffold a bilingual blog post (DE + EN)                                                      |
| `/new-team-member`                       | Scaffold a bilingual team member entry (DE + EN)                                              |

## 17. Claude Code setup

The template ships its own Claude Code configuration. Two layers cooperate.

**Project-local skills** live in `.claude/skills/` and auto-load when the repo is opened. They cover the things downstream users actually do:

| Skill                      | Trigger                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| `create-passionfruit-site` | Triggers outside any passionfruit repo when the user asks to start a new passionfruit site      |
| `passionfruit-content`     | Auto-loads on any content/i18n edit — bilingual rules, frontmatter shapes, page-registry care   |
| `passionfruit-design`      | Auto-loads on `.astro`/`.css` edits — design tokens, primitive selection, no-hex-in-components  |
| `passionfruit-a11y`        | Auto-loads on `aria-*`/`alt`/interactive-element edits — WCAG, alt-text, focus, reduced-motion  |
| `passionfruit-perf`        | Auto-loads on media/layout/page edits — image-loading, no-JS-when-CSS-suffices, third-party CSP |
| `onboard`                  | `/onboard` or "Greenleaf Digital" still present in the repo                                     |
| `brand`                    | `/brand`                                                                                        |
| `deploy`                   | `/deploy`                                                                                       |
| `new-post`                 | `/new-post`                                                                                     |
| `new-team-member`          | `/new-team-member`                                                                              |

**Plugins** are declared in `.claude/settings.json` under `enabledPlugins`. The template enables four from the default `claude-plugins-official` marketplace:

| Plugin                 | Why it's enabled                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `frontend-design`      | Production-grade design-system guidance — used by `/onboard` and any styling work  |
| `code-review`          | Multi-agent PR review with confidence scoring. Run before squash-merging           |
| `claude-md-management` | Keeps CLAUDE.md sharp as the project grows (see Section 2's self-improvement rule) |
| `playwright-skill`     | Browser automation for visually verifying UI changes on real pages                 |

Process-discipline plugins like `superpowers` are intentionally **not** enabled at project level — its TDD/spec/review loop is overkill for downstream non-technical users. Maintainers who want it should enable it at user level (`~/.claude/settings.json`).

**Plugin manifest** (`.claude-plugin/marketplace.json` + `plugin.json`) declares this repo as an installable Claude Code plugin. From any directory, users run `/plugin marketplace add passion4it-gmbh/passionfruit` (registers the catalog), then `/plugin install passionfruit@passionfruit` and `/reload-plugins` (or start a new session) to activate it, then `/passionfruit:create-passionfruit-site` (or just ask for a new passionfruit site) to bootstrap a fresh site without ever cloning the template manually. Downstream clones still get the skills automatically via `.claude/skills/`.

**MCP servers** ship in `.mcp.json` at the repo root. Local interactive sessions ask each user to approve them once. Cloud sessions (claude.ai/code) load them without asking, but the environment's network allowlist must include the server's host; Claude Projects threads skip `.mcp.json` entirely. Because the plugin's source is the repo root, the plugin bundles these servers too: they start wherever the plugin is enabled (every project for a user-scope install), and `/mcp` turns one off per project. Release-please bumps `plugin.json`'s version on each release so installed plugins pick up changes.

- **Astro Docs MCP** (`astro`) — `https://mcp.docs.astro.build/mcp`. First-party from the Astro team; gives Claude up-to-date Astro 7 docs without web search. Cloud environments need `mcp.docs.astro.build` under **Allowed domains**.
