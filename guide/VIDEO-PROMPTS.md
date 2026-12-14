# Every prompt from the video

These are all the prompts we sent to Claude Code to build Folio, test it with AI users and fix it, in the order you see them in the video. Copy them one at a time.

Each step ends the same way: check it in the browser, check the event in PostHog, commit, open a pull request, let CodeRabbit review it, merge.

---

## 1. Plan

```bash
pnpm create next-app@latest folio
```

Copy everything inside the starter files' `project/` folder (`CLAUDE.md` and `docs/`) into `folio/`. Then:

```bash
cd folio
claude
```

**The spec**

```text
We're building Folio, an AI site builder for one-page sites. Read CLAUDE.md,
docs/prototype/index.html and docs/prototype/editor.html first.

Then write docs/spec.md, a short spec a developer could build from, under 150
lines. It should cover:
- Who it's for: anyone who needs one good page fast, like a portfolio, a landing
  page for a product or a link page. And the one flow that matters: describe it
  → the AI builds the page live → edit → publish → share.
- The features: the landing page, Clerk sign-up, and a live AI build from a
  prompt (a design brief first, then one section at a time). Three templates (a
  portfolio, a landing page and a link page) as an optional start that the AI
  fills with the user's content. The editor as in the prototype, photo and
  project image uploads, publishing to /s/[slug] with a view counter, and a
  dashboard with settings.
- Two plans. Free: 10 AI edits a month, the badge, 7 days of stats. Pro at $9:
  200 edits, no badge, full stats.
- The site format and safety rules from CLAUDE.md.
- Analytics: the funnel prompt_submitted → signed_up → site_generated →
  site_edited → site_published, plus ai_edit_applied, site_viewed,
  paywall_shown, checkout_started and subscription_started. One flag,
  free-ai-allowance. One experiment comparing a fast and a strong model for the
  first draft. One survey question after the first build.
- Out of scope: custom domains, multiple pages, forms, e-commerce, teams.

End it with this build order: PostHog and the events file, landing page,
accounts, site format and safety layer, editor, AI build and chat edits,
templates, saving and image uploads, publishing and site views, billing, flag,
experiment and survey, deploy. Each step should fit in one session and end with
something I can see working in the browser. If you think the order should
change, tell me why first. And if anything important is unclear, ask me before
you write the spec.
```

Then add this to `CLAUDE.md` yourself:

```md
## Spec
The spec and the build order are in `docs/spec.md`. Before you start a step, read that step there.
```

---

## 2. Build

### PostHog and the events file

Run PostHog's setup wizard. Say yes when it offers the MCP server.

```bash
npx -y @posthog/wizard@latest
```

```text
Now create one typed events file from the analytics section of docs/spec.md.
It should define every event and its properties in one place, with one helper
for the browser and one for the server. Every event also carries environment
(dev or prod) and simulated, so we can separate dev, prod and AI-user traffic
later. If the PostHog wizard added any events, move them into this file too.
And send errors to PostHog error tracking, from both the browser and the server.
```

### Landing page

```text
Let's build the landing page. Use docs/prototype/index.html as the design and
match it closely: layout, copy and styles. Put the fonts and colors in one
shared place, because the editor will use them too. When someone sends a prompt
from the box, track it, along with whether they used one of the example chips.
Save the prompt so sign-up can pick it up later, then send them to /sign-up.
```

### Accounts

Create the app in the Clerk dashboard. Then copy Clerk's own setup prompt (Overview → Next.js → Agent setup → Copy prompt) and paste it into Claude Code.

Only if the sign-up page doesn't match your app:

```text
The sign-in and sign-up pages don't look like the rest of our app. Style them
like the prototype, with our fonts, colors and corners.
```

```text
Next on the build order: accounts. Every page except the landing page and the
/s/ pages needs an account. After sign-up, keep the prompt they typed on the
landing page and show it on a simple "your site is coming" page. The AI will
build from it in a later step. Track the sign-up once for each new account,
detected in the app, not with a webhook, and identify them in PostHog with their
Clerk user id.
```

### Site format and safety layer

Turn on plan mode first (Shift+Tab).

```text
Next on the build order: the site format and the safety layer. A site is
sections of HTML plus a theme, like CLAUDE.md says. Build the filter that cleans
every change, a few functions that are the only way to change a site, and the
part that turns a saved site into a page. The sections use Tailwind classes, so
make sure each page still gets its styles when it's shown. Then add tests that
try to sneak in scripts, event handlers, iframes and links that run JavaScript,
and check that every one gets removed. Last, put one hand-written sample
portfolio on a dev page so we can see it all work.
```

### Editor

```text
Next on the build order: the editor. Build it from docs/prototype/editor.html
and load the sample portfolio for now. Hand editing only, since the AI comes in
the next step: click to edit text, the floating toolbar, the Look and Sections
tabs, undo, and the desktop and phone preview. Every change goes through the
site functions. Track each edit and what kind it was, but not on every
keystroke.
```

### AI build and chat edits

```text
Next on the build order: the AI build. When someone submits a prompt, first
write a design brief: who it's for, a visual direction and the sections the site
needs. Then write one section at a time and stream each one into the editor
through the site functions, so the user watches the page build. Use a stronger
OpenAI model for this first draft. If the user has a prompt waiting from the
landing page, start with that one. Trace every model call with PostHog LLM
analytics, and track it when the first draft is done.
```

```text
Now the chat edits. When someone asks for a change, use a faster OpenAI model
and change only what they asked, through the site functions. Show what changed
in the chat with an undo button, and track each AI edit that gets applied. If
something is selected on the page, the change applies only to that.
```

### Templates

```text
Templates are next, and I'll design them in Claude on the web. Write
docs/template-prompts.md with three prompts that will get an AI to design a
really impressive one-page site: a portfolio, a landing page for a small product
and a link-in-bio page. Invent a believable person, product or shop for each. In
every prompt, describe who it's for, the visual style (colors, fonts, mood and
one standout layout idea), every section in order with what it says, and real
details like numbers, prices and places. Be specific, no vague words like modern
or clean. Each prompt must ask for a single HTML file with Tailwind from the CDN
and Google Fonts, no JavaScript, menu links that jump to sections on the same
page, real Unsplash photos with direct images.unsplash.com links, and a layout
that works on a phone.
```

Paste each of the three prompts into claude.ai, each in a new chat. Download each page as an HTML file and put all three in `docs/templates/`.

```text
Next on the build order: templates. I designed three pages in Claude and put them
in docs/templates/. Turn each one into a template in our site format: split it
into sections with Tailwind classes, and use the closest fonts and colors from
our theme options. Keep the design as close to the original as you can. Pages
can only load images from our own app, so download their images into the app,
next to our placeholder images. Store the templates in the code so every user
can pick them.
```

```text
Now let people start from a template. Right under the hero, add a short "Or
start from a template" row with the three templates as cards. Each card shows a
live preview of the top of the template, rendered from the template itself.
Picking one selects it and moves focus to the prompt box, and the example chips
under the box stay as they are. After picking, they describe what they need or
paste a resume, and the AI rewrites the template's content for them while
keeping its design. Use the faster model for this, since it's only rewriting
text. When the site is generated, also track how it started, from a prompt or a
template, and which template.
```

### Saving and image uploads

Create a Prisma Postgres database, and paste its connection string into `.env.local` as `DATABASE_URL`. Install Prisma's Claude Code plugin, restart Claude Code, and turn on plan mode.

```text
Next on the build order: saving. The Prisma Postgres connection string is
already in .env.local as DATABASE_URL, so make sure the Prisma CLI can read it
too. Set up Prisma ORM. Each site belongs to a Clerk user and stores its draft.
Autosave a moment after the user stops editing, not on every change, and keep
the last 20 versions so undo still works after a reload. Then add a dashboard
that lists the user's sites.
```

```text
Set up Vercel Blob for image uploads. Use the Vercel CLI with my personal Vercel
account: create a Vercel project called folio, link this folder to it, and
create a public Blob store for it. Make sure the Blob token ends up in
.env.local, and keep every value that's already in there.
```

```text
Now image uploads. Let signed-in users upload a profile photo and project images
to our Blob store, images only and up to 4 MB each. Replace the placeholder
image picker with it, and make sure the filter allows images from our Blob store
and our own app, and no other image host. Also let them paste an image link
instead: our server downloads the image into our Blob store, so the page still
only loads images from our own storage.
```

### Publishing and site views

```text
Next on the build order: publishing. Add a Publish button to the editor that
copies the current draft into a published version at /s/their-name. Render
published pages on the server from the published version only, with no
JavaScript except the view counter. Draft changes don't go live until they
publish again. Add site settings for the address, the title and description
people see when the link is shared, and unpublish. Track each publish.
```

```text
Now site views. When a published page opens, its small view counter tells our
server, and our server sends the view to the second PostHog project with the
site, the referrer and any utm_source. Don't create a person in PostHog for
visitors. On the dashboard, show each site's views over the last 30 days and the
top places visitors came from. Read them from PostHog's query API with our
personal API key, on the server only, and cache the numbers for a few minutes.
```

### Billing

In the Clerk dashboard, turn on Billing and add a Pro plan at $9 a month, with the key `pro`. Turn on plan mode.

```text
Next on the build order: billing. Add a pricing page with Clerk's pricing table.
Free users get 10 AI edits a month, hard-coded for now, counted per user and
month. Every AI request counts as one edit, whether it's a first draft, a
template fill or a chat edit. When they run out, show a paywall instead of
running the edit, and track that the paywall was shown and why. Pro users get
200 edits, no "Made with Folio" badge on their published page, and their full
view history. Free users see the last 7 days. Read plans only from Clerk, and
the Pro plan's key is pro. Track when they open checkout, and track the new
subscription once when they become Pro, detected in the app, not with a webhook.
```

### Teams

In the Clerk dashboard, turn on Organizations and set membership to optional.

```text
Next, teams. I've turned on Clerk Organizations, and personal accounts are still
allowed. Let people create a team and invite teammates with Clerk's organization
components, and put the team switcher next to the user menu. A site belongs to
whoever is active when it's created, the person or the team, and everyone on a
team can see and edit its sites. Only team admins can publish, unpublish or
delete a team's site. AI edits still count against the person who makes them.
Add whether a site belongs to a team to the events for generating and publishing
a site, so we can compare team sites with personal ones later.
```

### Flag, experiment and survey

```text
Next on the build order: the flag, the experiment and the survey. Start with
the free limit. Use the PostHog MCP to create a feature flag called
free-ai-allowance, on for everyone, with the number 10 in its payload. Read it
on the server instead of the hard-coded 10, and if PostHog can't be reached,
fall back to 10.
```

```text
Now the experiment. Use the PostHog MCP to create an experiment called
first-draft-model with two variants: strong (the current model) and fast (the
faster model). The goal is more people publishing a site. Launch it. Use the
variant to pick the model for first drafts from a prompt only, since templates
keep the faster model. Record the variant on the first-draft event and on its
LLM trace.
```

Make sure surveys are turned on in PostHog → Settings → Surveys.

```text
Last, the survey. Use the PostHog MCP to create a one-question survey that
shows up in the editor right after a site build finishes: "How close is this to
what you had in mind?" on a 1 to 5 scale. Show it once per person, and trigger
it from the browser, because PostHog's survey rules only see browser events.
```

### Deploy

First, run CodeRabbit's Deep Scan on the whole repo (CodeRabbit → Secure → Run deep scan) and fix what it finds.

```text
Last on the build order: ship it with the Vercel CLI. Add every variable from
.env.local to the Vercel project for production, using the same keys we've been
building with, and skip any that Vercel already has, like the Blob token. Only
the production deployment should mark events as prod, not preview deployments.
Connect the project to our GitHub repo so every merged pull request deploys,
then deploy to production.
```

For a real launch, use production keys for Clerk, PostHog and the database instead.

---

## 3. Test with AI users

```text
Next, I want to test the app with AI users: AI agents that use the live site in
real browsers, the way real people would. First, the app has to tell them apart
from real users. When someone opens any page with ?swarm=<persona type>,
remember it in a cookie and mark every event from that browser as simulated,
along with the persona type. That includes events sent from the server, events
before sign-up and views of published sites.
```

Make sure session replay, autocapture, exception autocapture and surveys are on in PostHog → Settings. Merge, and wait for the deployment to finish. The AI users only use the live site.

```text
Now build an AI-user runner in swarm/, outside the app. Use Playwright, so each
AI user is a real browser on the live site, opened with ?swarm=. Make each
browser look like normal Chrome, because PostHog ignores browsers it thinks are
bots.

Give each user a persona from the fast OpenAI model: who they are, what they
want from Folio, how patient they are and how they feel about paying. Then the
model drives the browser. It sees the page and picks the next step. Don't script
outcomes: publishing, giving up and upgrading are its own call.

They sign up with a +clerk_test email and the 424242 code using Clerk's testing
tokens, and pay with the test card only if they decide to. Some come back for a
second session or visit published sites from different referrers. Never send
events to PostHog directly.

Each user ends with a short report of what it tried and why it stopped, checked
against the page: a publish only counts if the link opens. Add a user limit, a
budget, a cleanup script that deletes the test users and their sites, and a
5-user pilot that checks its events reached PostHog and reports the cost per
user. When it's built, run the pilot.
```

The pilot takes about 30 minutes. When it looks good:

```text
Use the PostHog MCP to set the free-ai-allowance flag to 3. Then start the full
AI-user run with 50 users.
```

When the run is done:

```text
The AI-user run is done. Use the PostHog MCP to set the free-ai-allowance flag
back to 10.
```

---

## 4. Fix it and prove it

```text
Use the PostHog MCP to look at what the AI users did: the funnel from prompt to
published site, where people drop off, the replays of people who left, and any
errors. Give me a short list of the problems you find, biggest first, with the
numbers behind each one. Don't change any code yet.
```

```text
Fix the problems on that list. Put the changes people will see behind a PostHog
experiment, with publishing a site as the goal. Tell me the experiment's name.
```

Review, merge, and wait for the deployment.

```text
Use the PostHog MCP to launch the experiment. Then delete the last run's AI
users and run the AI users again with 40 new ones.
```

When the run is done, open the experiment's results in PostHog. If the fix won, ship it to everyone.
