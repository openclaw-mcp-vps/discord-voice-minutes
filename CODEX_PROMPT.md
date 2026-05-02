# Build Task: discord-voice-minutes

Build a complete, production-ready Next.js 15 App Router application.

PROJECT: discord-voice-minutes
HEADLINE: Generate meeting minutes from Discord voice calls
WHAT: Records Discord voice channels and generates structured meeting minutes with action items
WHY: Remote teams use Discord for meetings but lose track of decisions made
WHO PAYS: Remote teams, gaming companies, Discord communities
NICHE: remote-work
PRICE: $$12/mo

ARCHITECTURE SPEC:
A Next.js web app that integrates with Discord's API to record voice channel audio, processes it through speech-to-text services, and uses AI to generate structured meeting minutes. Users authenticate with Discord, select channels to monitor, and receive automated summaries with action items.

PLANNED FILES:
- app/page.tsx
- app/dashboard/page.tsx
- app/api/discord/auth/route.ts
- app/api/discord/webhook/route.ts
- app/api/recordings/route.ts
- app/api/transcribe/route.ts
- app/api/generate-minutes/route.ts
- app/api/lemonsqueezy/webhook/route.ts
- components/ui/recording-list.tsx
- components/ui/minutes-viewer.tsx
- components/discord-channel-selector.tsx
- lib/discord.ts
- lib/transcription.ts
- lib/ai-minutes.ts
- lib/lemonsqueezy.ts
- lib/db.ts

DEPENDENCIES: next, tailwindcss, discord.js, @discordjs/voice, openai, prisma, @prisma/client, @lemonsqueezy/lemonsqueezy.js, stripe, next-auth, react-hook-form, zod, lucide-react

REQUIREMENTS:
- Next.js 15 with App Router (app/ directory)
- TypeScript
- Tailwind CSS v4
- shadcn/ui components (npx shadcn@latest init, then add needed components)
- Dark theme ONLY — background #0d1117, no light mode
- Stripe Payment Link for payments (hosted checkout — use the URL directly as the Buy button href)
- Landing page that converts: hero, problem, solution, pricing, FAQ
- The actual tool/feature behind a paywall (cookie-based access after purchase)
- Mobile responsive
- SEO meta tags, Open Graph tags
- /api/health endpoint that returns {"status":"ok"}
- NO HEAVY ORMs: Do NOT use Prisma, Drizzle, TypeORM, Sequelize, or Mongoose. If the tool needs persistence, use direct SQL via `pg` (Postgres) or `better-sqlite3` (local), or just filesystem JSON. Reason: these ORMs require schema files and codegen steps that fail on Vercel when misconfigured.
- INTERNAL FILE DISCIPLINE: Every internal import (paths starting with `@/`, `./`, or `../`) MUST refer to a file you actually create in this build. If you write `import { Card } from "@/components/ui/card"`, then `components/ui/card.tsx` MUST exist with a real `export const Card` (or `export default Card`). Before finishing, scan all internal imports and verify every target file exists. Do NOT use shadcn/ui patterns unless you create every component from scratch — easier path: write all UI inline in the page that uses it.
- DEPENDENCY DISCIPLINE: Every package imported in any .ts, .tsx, .js, or .jsx file MUST be
  listed in package.json dependencies (or devDependencies for build-only). Before finishing,
  scan all source files for `import` statements and verify every external package (anything
  not starting with `.` or `@/`) appears in package.json. Common shadcn/ui peers that MUST
  be added if used:
  - lucide-react, clsx, tailwind-merge, class-variance-authority
  - react-hook-form, zod, @hookform/resolvers
  - @radix-ui/* (for any shadcn component)
- After running `npm run build`, if you see "Module not found: Can't resolve 'X'", add 'X'
  to package.json dependencies and re-run npm install + npm run build until it passes.

ENVIRONMENT VARIABLES (create .env.example):
- NEXT_PUBLIC_STRIPE_PAYMENT_LINK  (full URL, e.g. https://buy.stripe.com/test_XXX)
- NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY  (pk_test_... or pk_live_...)
- STRIPE_WEBHOOK_SECRET  (set when webhook is wired)

BUY BUTTON RULE: the Buy button's href MUST be `process.env.NEXT_PUBLIC_STRIPE_PAYMENT_LINK`
used as-is — do NOT construct URLs from a product ID, do NOT prepend any base URL,
do NOT wrap it in an embed iframe. The link opens Stripe's hosted checkout directly.

After creating all files:
1. Run: npm install
2. Run: npm run build
3. Fix any build errors
4. Verify the build succeeds with exit code 0

Do NOT use placeholder text. Write real, helpful content for the landing page
and the tool itself. The tool should actually work and provide value.


PREVIOUS ATTEMPT FAILED WITH:
Codex exited 1: Reading additional input from stdin...
OpenAI Codex v0.121.0 (research preview)
--------
workdir: /tmp/openclaw-builds/discord-voice-minutes
model: gpt-5.3-codex
provider: openai
approval: never
sandbox: danger-full-access
reasoning effort: xhigh
reasoning summaries: none
session id: 019deaa8-2e5f-71c0-a2ca-c64c0c828b01
--------
user
# Build Task: discord-voice-minutes

Build a complete, production-ready Next.js 15 App Router application.

PROJECT: discord-voice-minutes
HEADLINE: Generate meetin
Please fix the above errors and regenerate.