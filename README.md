# Folio starter files

These are the starter files for the JavaScript Mastery video where we build Folio, an AI website builder for one-page sites, with Claude Code. Then we test it with AI users and run it with PostHog analytics.

Watch the video: TODO_VIDEO_LINK

## What's inside

There are two folders. Copy what's inside `project/` into your app. Read what's in `guide/`.

```
folio-starter-files/
├── project/                    # copy what's inside into your app's folder
│   ├── CLAUDE.md               # Folio's rules for Claude Code: stack, design, product quality, rules
│   └── docs/prototype/
│       ├── index.html          # clickable prototype of the landing page
│       └── editor.html         # clickable prototype of the editor
└── guide/                      # read these
    ├── VIDEO-PROMPTS.md        # every prompt from the video, in order
    ├── SAAS-PROMPT-GUIDE.md    # how to plan your own SaaS with AI, in 8 steps
    └── prototype-prompt.md     # the prompt to make a prototype of your own idea
```

## Quick start

1. Create the Next.js app:

   ```bash
   pnpm create next-app@latest folio
   ```

2. Copy everything inside `project/` (`CLAUDE.md` and `docs/`) into your new `folio/` folder.

3. Open Claude Code in the app:

   ```bash
   cd folio
   claude
   ```

4. Open `guide/VIDEO-PROMPTS.md` and send the first prompt, the spec. Then go through the rest one at a time, in order.

Every step ends the same way: check it in the browser, check that the event shows up in PostHog, commit, open a pull request, let CodeRabbit review it, and merge.

## What you need

Tools:

- [Node.js](https://nodejs.org) runs the app.
- [pnpm](https://pnpm.io) is the package manager we use for the whole build.
- [Claude Code](https://claude.com/claude-code) writes the code from the prompts.

Accounts:

- [Clerk](https://clerk.com) handles sign-up and sign-in, teams and billing for the Pro plan.
- [PostHog](https://posthog.com) handles events, error tracking, session replay, LLM analytics, feature flags, experiments and surveys. You'll make a second project for views of published sites.
- [CodeRabbit](https://coderabbit.ai) reviews every pull request and runs a security scan of the whole repo before deploy.
- [Prisma Postgres](https://www.prisma.io/postgres) is the database, used with Prisma ORM.
- [Vercel](https://vercel.com) hosts the app, and Vercel Blob stores uploaded images.
- [OpenAI](https://platform.openai.com) provides the models that build and edit sites and drive the AI users.

## Using it for your own idea

Want to build your own SaaS instead of Folio? Start with `guide/SAAS-PROMPT-GUIDE.md`. It's the process we used for Folio, in 8 steps, and every step has a prompt you can fill in.

To make a prototype of your idea, use the template in `guide/prototype-prompt.md`.

Then swap Folio's details in `CLAUDE.md` for your own: what the app is, your stack, your design source and your rules. Folio's file shows you the shape.

## A quick note

This repo has no app code. Claude Code builds the app, step by step, from the prompts in `guide/VIDEO-PROMPTS.md`.

Never commit your `.env` files. Your keys belong in `.env.local`, not in Git.
