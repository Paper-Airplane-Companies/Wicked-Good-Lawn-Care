# wickedgoodlawn.com (Wicked Good Lawn Care)

## What this site is for
A homeowner should know what services are offered, that the area they live in is covered, and how to get a quote, all within one scroll on a phone.

## Audience
Homeowners in High Springs, Alachua County, and the surrounding North Florida area. Many are busy families, veterans, and people who want a reliable local operator.

## Stack
Next.js 14 App Router with TypeScript and Tailwind CSS. Blog posts are Markdown files in content/blog read with gray-matter and remark. Service pages live in app/services/<service>/.

How to run it locally. `npm install` then `npm run dev` and visit http://localhost:3000. Run `npm run build` and `npm run lint` before calling anything done.

## Pages
Home (app/page.tsx), services (gutter-cleaning, lawn-mowing, mulching, seasonal-cleanup, shrub-sculpting), blog, gallery, book.

## Brand
Take colors and fonts from tailwind.config.ts and app/globals.css. Reuse what is there. The tagline on the site is 'Excellence starts at the root.'

## Facts you may use
Veteran owned, family owned, serving Alachua County and the surrounding area. Follows UF/IFAS best practices, mulches clippings, keeps clippings out of storm drains. Brandon wrote a lawn care book sold on Amazon. Only use reviews that already exist on the site or that Brandon supplies. Never write new testimonials. Never publish prices unless Brandon provides them.

Brandon's writing rules (apply to every word that ships)
- No emojis. No em dashes. Avoid semicolons. Avoid colons in body copy.
- Short, direct sentences. Sounds like an operator talking, not a brochure.
- Banned phrases include "game changer", "unlock your potential", "take it to the next level", "synergy", "let's dive in", "in today's fast-paced world".
- Never invent facts, stats, testimonials, quotes, pricing, credentials, client names, or results. If something is missing, leave a clearly marked TODO for Brandon instead of filling the gap.

## How work gets done here
- Use the agents in .claude/agents for focused work. site-designer for layout and visuals, copy-editor for words, seo-specialist for search, content-publisher for new posts, qa-reviewer before anything ships.
- Every change ends with a qa-reviewer pass.
- Make changes on a branch and open a pull request. Do not push straight to main.
- Prefer turning things off (commenting out, hiding) over deleting while a change is in progress. Clean up at the end.
