# IDBI Pulse — Predictive Cash-Flow Twin & Pre-emptive Micro-Credit Engine

**Team TechNova** · IDBI Innovate 2026 · Open Track: Novel Banking Innovation

## Problem statement

Gig workers and micro-entrepreneurs earn in unpredictable daily bursts but are billed
on a monthly cycle. Banks currently only react to financial stress *after* it hits,
through slow, application-based loans — pushing customers toward costly informal
lenders.

## What this is

IDBI Pulse is a live "financial digital twin" concept: it continuously reads a
customer's transaction rhythm (UPI, Account Aggregator, gig-platform payouts) and
forecasts a **Cash-Flow Stress Score 7–15 days ahead**. Before the customer feels the
pinch, it proactively offers an instant micro-credit line, negotiates bill deferment
with billers directly, or nudges the customer to save on high-income days.

This repository contains a **static, interactive front-end prototype** — a single
`index.html` file — that demonstrates the product experience end to end: the landing
pitch, a live animated "pulse" of a customer's cash flow, and a click-through demo of
the actual in-app flow (dashboard → stress alert → credit offer → bill deferred).

There is no backend in this prototype — all data shown is illustrative/mocked, which
is standard and expected for a hackathon proof-of-concept.

## Tech stack

Plain HTML, CSS and JavaScript — no build step, no dependencies, no framework. This
was a deliberate choice so the prototype can be opened, edited, and deployed by
anyone on the team in seconds.

## Run it locally

Just open `index.html` in any browser. Or, if you want a local server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy it (two easy options)

### Option A — Netlify Drop (fastest, no account setup friction)
1. Go to https://app.netlify.com/drop
2. Drag the `index.html` file (or this whole folder) onto the page
3. Netlify gives you a live URL immediately — that's your **Deployment Link**

### Option B — GitHub Pages (if you want the code + live link tied together)
1. Push this folder to a new GitHub repository (see below)
2. In the repo, go to **Settings → Pages**
3. Under "Build and deployment", set **Source: Deploy from a branch**, branch
   `main`, folder `/ (root)`
4. Save — GitHub gives you a URL like `https://<username>.github.io/<repo>/`
   within a minute or two — that's your **Deployment Link**

## Push this to GitHub (for your Repository Link)

From this folder:

```bash
git init
git add .
git commit -m "IDBI Pulse prototype — Team TechNova"
git branch -M main
git remote add origin https://github.com/<your-username>/idbi-pulse.git
git push -u origin main
```

Then copy the repository URL (`https://github.com/<your-username>/idbi-pulse`) into
the **GitHub Repository Link** field, and your live URL from Option A or B into the
**Deployment Link** field.

## Team

- **Srinithi S** — Team Lead, TechNova
