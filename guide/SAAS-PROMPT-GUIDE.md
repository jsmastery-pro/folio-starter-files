# How to plan a SaaS with AI

This is the process I used for Folio, so you can use it for your own idea.

Here's the thing: the code is the easy part now. What makes or breaks your app is everything around it. The idea, the plan, the rules you give the AI, and what you measure once it's live.

Every step below has a prompt. Copy it, fill in the [brackets] and go.

**In the starter files:**
- `guide/SAAS-PROMPT-GUIDE.md`: this guide
- `guide/VIDEO-PROMPTS.md`: every prompt from the video, in order
- `guide/prototype-prompt.md`: the prompt for your own prototype
- `project/`: copy what's inside into your app's folder
  - `CLAUDE.md`: Folio's rules for Claude Code
  - `docs/prototype/`: Folio's prototype

---

## The plan, in 8 steps

1. Nail the idea
2. Prototype it
3. Write your rules
4. Architect it
5. Write the spec
6. Decide what to measure
7. Write your build prompts
8. Build, ship, test, fix

Steps 1 to 6 happen before any real code. A day or two of work that saves you weeks.

---

## 1. Nail the idea

Answer these four, one sentence each:

1. **What does it do?**
2. **Who is it for?**
3. **Why would they use it instead of what they use today?**
4. **What's the one flow that matters?** For Folio: describe it → watch it build → edit → publish → share.

Can't answer number 3 in two sentences? Stop and fix that first. No amount of good code saves an app nobody needs.

```text
Pressure-test my SaaS idea like a skeptical co-founder. Don't be nice.

What it does: [one sentence]
Who it's for: [the user]
Why they'd pick it over what they use today: [your answer]
The one flow that matters: [step → step → step]

First, ask me up to 5 questions about what's vague or risky, and wait for my
answers. Then give me the 3 biggest reasons it could fail, and how I could
check each one in a week. Last, tell me the smallest first version that still
proves people want it.
```

✅ You're done when you have four clear answers and a list of what's not in version one.

---

## 2. Prototype it

Before you build anything, have an AI make a clickable HTML prototype. No backend, fake data, just your main screens.

Skip this, and you'll tell your coding agent "make me a nice dashboard", then spend days fixing layouts you never wanted. With a prototype, it builds from something you already approved.

The prompt is in `guide/prototype-prompt.md`.

- Only prototype the screens in your one flow.
- Change one thing per round. Never ask for a full rewrite.
- Check it on desktop and on your phone.

✅ You're done when you can click through your one flow and you like it.

---

## 3. Write your rules

`CLAUDE.md` is the file Claude Code reads at the start of every session. It's where you put everything the AI should never decide on its own.

Open Folio's `CLAUDE.md` and you'll see six parts: what the app is, the stack, working habits, design, product quality and the rules.

The rules are the part you write yourself. Simple test: would you be upset if the AI decided this on its own? Then it's a rule. Folio's:

- AI output gets cleaned before it's saved. Never trust what a model writes.
- Plans come from Clerk, never our database. Nobody makes themselves Pro by editing a row.
- Every analytics event lives in one typed file. So one file can't say `signup` while another says `signed_up`.
- Every AI call is traced. The AI is our biggest cost.

```text
Read docs/prototype/ and help me write CLAUDE.md. Keep it under 50 lines.

The app: [two sentences]
The stack: [framework, database, auth, payments, analytics, AI, hosting]
My habits: [package manager, "the build must pass before a step is done"]

Make the prototype the source of truth for the design. Add a product quality
section: fill in missing screens in the same style, small touches are your
call, new features are not, and tell me what you added at the end of each
step.

Leave the Rules section empty. I'll write it. Then tell me if any of my rules
are unclear, clash, or miss something obvious.
```

✅ You're done when every rule in it is one you'd defend.

---

## 4. Architect it

Some decisions are expensive to change later. Make them now. No diagrams needed, just answers:

- **What do you store, and who owns it?**
- **Where does each kind of truth live?** Users in auth, plans in billing, everything else in your database.
- **What don't you trust?** User input and AI output. Where does each get cleaned?
- **What costs money per user?** AI, storage, emails. How will you see it?
- **What happens if a service goes down?**

```text
Read CLAUDE.md and docs/prototype/. Before we write a spec, propose the
architecture. No code.

Cover the data model and who owns what, where each kind of truth lives, what
we don't trust and where it gets cleaned, what runs on the server vs the
browser, what costs money per user, and what happens if each outside service
goes down.

Keep it short. Then give me the 3 decisions you're least sure about, with the
trade-off for each, and let me pick.
```

✅ You're done when you can explain where your data lives in one minute.

---

## 5. Write the spec

Now the spec. Still no code. This is the AI thinking with you.

Two parts matter most:

**Out of scope.** The list of things you're allowed to not build. For Folio: custom domains, multiple pages, forms, e-commerce. Every item there is a week you're not wasting.

**The build order.** Each step needs the one before it, fits in one session, and ends with something you can click. Two rules that work for almost any SaaS:

- Analytics first, so every feature ships with its event.
- Value before money. Build the one flow, then billing.

```text
We're building [name], [one sentence]. Read CLAUDE.md and docs/prototype/
first.

Then write docs/spec.md, a short spec a developer could build from, under 150
lines. Cover:
- Who it's for and the one flow: [step → step → step]
- The features: [in the order a user meets them]
- The plans: [Free: ... Pro at $X: ...]
- The rules from CLAUDE.md that shape the design
- Analytics: the funnel [event → event → event], plus [other events]
- Out of scope: [what you're not building yet]

End it with this build order: [your steps]. Each step should fit in one
session and end with something I can see working in the browser. If you think
the order should change, tell me why first. If anything important is unclear,
ask me before you write it.
```

Then add this to `CLAUDE.md`, so every new session finds the plan:

```md
## Spec
The spec and the build order are in `docs/spec.md`. Before you start a step, read that step there.
```

✅ You're done when the spec has an out-of-scope list and a build order.

---

## 6. Decide what to measure

This is the step most people skip. And it's the one that tells you, later, if your app actually works.

1. **Activation.** The moment a user gets real value. For Folio, it's publishing a site in their first session. Signing up proves nothing. Publishing proves value.
2. **The funnel.** Your one flow as events. Every arrow is a place people leave.
3. **Money.** Paywall shown → checkout started → subscribed.
4. **AI cost.** What each user costs you. An AI app can quietly lose money on every free user.
5. **One test.** A flag for a number you'll want to change without a deploy, and an experiment for a choice you're not sure about.

Two things that silently break funnels:

- **Anonymous → signed up.** If people do something before signing up, make sure analytics knows it's the same person afterwards.
- **Test traffic.** Tag every event with dev or prod, and real or test, from day one.

```text
Read docs/spec.md and help me write its analytics section.

Activation: [one sentence]
The one flow: [step → step → step]

Give me the funnel events in order, named like signed_up, with the properties
I'd need to answer "who left, and why?" Then the money events, AI cost
tracking, one feature flag and one experiment worth running. Last, tell me
where this funnel could break without me noticing.

Fewer events, better properties.
```

✅ You're done when every step of your one flow has an event.

---

## 7. Write your build prompts

Once `CLAUDE.md` and the spec exist, your prompts get short. Most of Folio's are under ten lines. A good one has:

1. **Where you are.** "Next on the build order: publishing."
2. **What the user sees and does.** Behavior, not code.
3. **The rule that matters most here.** "Read plans only from Clerk."
4. **What to track.** "Track each publish."
5. **The edge case.** "Draft changes don't go live until they publish again."

Leave out what's already in `CLAUDE.md`, and how to write the code.

Bad:

```text
Build the landing page. Make it look nice and add analytics.
```

Good:

```text
Let's build the landing page. Use docs/prototype/index.html as the design and
match it closely: layout, copy and styles. Put the fonts and colors in one
shared place, because the editor will use them too. When someone sends a prompt
from the box, track it, along with whether they used one of the example chips.
Save the prompt so sign-up can pick it up later, then send them to /sign-up.
```

### Let the AI write them

You don't have to write every prompt yourself. Run this in Claude Code, so it can see your project:

```text
Read CLAUDE.md, docs/spec.md and the code so far. Write the prompt for the next
step on the build order: [step].

Under 10 lines. Describe what the user sees and does, not how to code it.
Include the one rule that matters most, what to track and the edge case most
likely to go wrong. Skip anything CLAUDE.md already covers.

Before you write it, ask me up to 3 questions about anything you'd have to
guess.
```

Read it before you send it. If you don't understand a line, cut it.

✅ You're done when you'd be happy reading the prompt out loud to another developer.

---

## 8. Build, ship, test, fix

All the prompts for this part are in `VIDEO-PROMPTS.md`. Here's the loop for every step:

1. Send the prompt.
2. Check it in the browser, on desktop and phone.
3. Check the event arrived in your analytics. No event, not done.
4. Open a pull request and let an AI reviewer check it.
5. Merge, next step.

Something broken? Describe what you see, not what the code should do:

```text
When I [action], [what happens]. I expected [what should happen]. Find out why
before you change anything.
```

**Before you ship,** scan the whole codebase for security issues, not just each pull request. Every piece looked fine on its own. Check it as one app.

**Before real users,** test with AI users. Your first real users won't email you when they get stuck. They just leave. AI users find those problems first, and they cost cents.

**Then read the data, in this order:**

| Question | Where to look |
|---|---|
| Where do people leave? | Your funnel |
| Who leaves? | The funnel, broken down by user type |
| Why do they leave? | Session replays of people who left |
| Is something broken? | Error tracking |
| Is the AI worth it? | AI cost per user, and your model experiment |

Numbers tell you where. Replays tell you why.

**Once it's live, do this every week.** Fifteen minutes, four charts:

| If this happens | Do this |
|---|---|
| Activation drops | Watch replays at the step where people leave |
| Cost per user goes up | Check which model or feature is behind it |
| Paid signups stay flat | Test your free limit or your paywall with a flag |
| Errors go up | Fix those first, before anything else |

Change one thing at a time. Otherwise you'll never know what worked.

**Then fix it and prove it.** Put the fix behind an experiment, so half your users get it. If it wins, ship it to everyone. If not, you just avoided shipping something that doesn't help.

---

## Mistakes I see all the time

- Building before you can say why anyone would use it.
- Skipping the prototype. You end up designing it anyway, one bug fix at a time.
- Letting the AI write your rules.
- No out-of-scope list, so everything ends up in scope.
- Steps too big to check in one session.
- "I'll add analytics later." Later never comes.
- Sending a prompt you don't understand.
- Shipping a fix without proving it worked.
