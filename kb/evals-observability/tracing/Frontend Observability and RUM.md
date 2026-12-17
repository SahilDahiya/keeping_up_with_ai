---
title: Frontend Observability and RUM
kind: blog
topic: evals-observability
subtopic: tracing
secondary_topics: []
summary: 'Pydantic Logfire ships Frontend Observability and Real User Monitoring:
  page loads, Core Web Vitals (LCP/INP/CLS at p75), slow interactions/requests, and
  (in early access) session replay, source maps and CSP monitoring, all joined to
  backend traces in one timeline instead of a separate browser-tooling stack.'
triage: null
skip_reason: null
source: pydantic
url: https://pydantic.dev/articles/frontend-observability-launch
author: Carter Socha
published: '2026-12-16'
fetched: '2026-12-17T06:16:08Z'
classifier: claude
taxonomy_rev: 2
words: 1827
content_sha256: ea4008ef7847e733c103baa50d68fdee72ab1827ea4c63a9022dc32cff495ea3
---

# Frontend Observability and RUM

Today we're shipping **Frontend Observability** in [Pydantic Logfire](https://pydantic.dev/logfire): page loads, Core Web Vitals, slow interactions and slow requests from real user sessions, in the same traces as your backend. It's generally available on every plan. Session Replay, which shows you what the user saw, is in early access alongside it, as are source maps and Content Security Policy monitoring.

## Why Frontend Observability?

Say a customer writes in: saving an invoice takes forever. You open the trace for `POST /api/invoices`. It took 140ms and raised nothing.

Both things can be true. The request was fast and the customer waited four seconds, because the wait happened where a backend trace can't look. The click handler held the main thread before the request went out, and the page re-rendered a 2,000-row table when the response came back. From the server, that session looks healthy.

You could add a [separate browser tool](https://pydantic.dev/articles/best-sentry-alternatives), with its own SDK and its own session IDs, and line its sessions up with your backend traces by timestamp. In [Logfire](https://pydantic.dev/logfire) the browser is one more service in the trace.

> "From paint time in the browser all the way down to your database, you want one thing looking at that whole stack for you."
>
> — Anthony Corletti, Founding Engineer, Crosby

## What the Frontend page shows

Open **Frontend** in your project and pick a time range. For each frontend application you get:

- **Page loads** and load-time summaries: how much traffic there was and how long people waited.
- **Core Web Vitals.** LCP, INP and CLS from real page loads, at p75 by default.
- **What's slow.** The page elements and interactions behind the poor results.
- **Top pages**, **Requests → Resources** and **Requests → API calls**, to tie a slow experience to a route, an asset or a request.
- **Top errors**, each linked to the matching records in Live view.

Filter by page, domain, country or application version. See traffic breakdowns by browser and operating system.

![The Frontend page in Logfire for one application: 18,000 page loads, 63 JavaScript errors, a 1.42 second p75 load time, and p75 LCP, INP and CLS from real browser sessions](https://pydantic.dev/assets/blog/frontend-observability-launch/frontend-overview.png)


A p75 LCP of 4.1 seconds tells you a page is slow for a lot of people. It doesn't tell you what to change. So Logfire shows the LCP element, the INP interaction target and the element involved in the largest layout shift, when the browser reports them, with the number of samples behind each one. These elements help narrow the search, though they don't always identify the cause:

![Two panels. Largest Contentful Paint elements lists img.hero-banner at 4.10 seconds over 4,200 samples, then video#promo and div.card > img. Slowest interactions lists button#save at 420 milliseconds over 640 samples, then a.nav-link](https://pydantic.dev/assets/blog/frontend-observability-launch/vitals-attribution.png)


One slow image across 4,200 samples is worth an investigation. A selector that shows up three times probably isn't.

CSS selectors drift as class names change between builds. Put `data-logfire-component="MessageList"` on a section and Web Vital targets inside it report under that name instead.

## One trace from the click to the query

The browser SDK sends trace context with same-origin fetch and XMLHttpRequest calls by default. For cross-origin APIs, configure trace propagation and allow the tracing headers in CORS. An instrumented backend can then continue the trace, so the click, the request and the queries behind it sit in one tree. An illustrative example:

```text
click  "Save invoice"                     browser
└── POST /api/invoices                    browser
    └── POST /api/invoices                api
        ├── SELECT ... FROM customers     postgres
        └── INSERT INTO invoices          postgres
```
Browser spans land in the same store as everything else you send to Logfire, and answer to the same SQL. Which elements are behind poor LCP, by route:

```sql
select
  coalesce(
    nullif(attributes->>'logfire.page.route', ''),
    attributes->>'logfire.page.url.path',
    attributes->>'url.path'
  ) as route,
  attributes->>'web_vital.lcp.target' as element,
  approx_percentile_cont(0.75) within group (
    order by cast(attributes->>'web_vital.value' as double)
  ) as p75_ms,
  count(*) as samples,
  count(*) filter (
    where attributes->>'web_vital.rating' = 'poor'
  ) as poor_samples
from records
where span_name = 'web_vital.lcp'
  and attributes->>'web_vital.lcp.target' is not null
  and attributes->>'web_vital.value' is not null
group by 1, 2
order by poor_samples desc
limit 20
```
Join that to your backend spans, put it on a dashboard, or alert on it. It's the `records` table you (well, your agent) already query.

> "We moved POPJAM completely off Sentry to Logfire. With frontend observability and session replay sitting next to our backend and agent traces, we can follow a user's click all the way to the agent call behind it, in one place."
>
> — Doruk Gezici, Founder, POPJAM.IO

## A token you can put in a bundle

When we [wrote about JavaScript observability in January](https://pydantic.dev/articles/javascript-observability), browser telemetry had to go through a proxy on your own backend. A Logfire write token in client-side code is a token anyone can copy out of DevTools.

A **frontend application** gives your web app a stable service name and a restricted token. It can't read project data. Anyone who copies it can still submit data for that application, but ingest pins the service name, namespace and environment, so it can't report as another service. Create the application under **Frontend › Create application**, then:

```bash
npm install @pydantic/logfire-browser
```
```ts
import * as logfire from '@pydantic/logfire-browser'
logfire.configureFrontend({
  // Copy both values from the frontend application page.
  baseUrl: 'https://logfire-us.pydantic.dev',
  token: '<frontend-application-token>',
})
```
Call it once, before your app registers listeners or makes requests. That turns on request and interaction tracing, uncaught errors and unhandled promise rejections, and Web Vitals as both spans and metrics.

Three things are worth knowing on day one:

- **Set a route name in a single-page app.** Without one, `/projects/123` and `/projects/456` are two pages. There are helpers for React Router, TanStack Router and Vue Router, and recipes for Next.js and SvelteKit in the [routes guide](https://pydantic.dev/docs/logfire/instrument/typescript/packages/browser/identity/).
- **If you only want failures, use `profile: 'errors'`.** A trace is exported only when one of its spans has an error or a 5xx response. The whole trace is kept, so the click and the request around a failure stay together, and healthy traces are dropped in the browser. The errors profile also turns off document-load spans and Web Vitals by default. See [Errors and data volume](https://pydantic.dev/docs/logfire/instrument/typescript/packages/browser/errors/).
- **Content blockers block telemetry endpoints.** You don't need a proxy to keep the token secret, but a [first-party ingest domain](https://pydantic.dev/docs/logfire/instrument/typescript/frontend-custom-domain/) gets more of your data through.

## Session Replay, in early access

Some failures only make sense once you watch them: the user had already clicked **Save** twice, or the dialog sat behind a banner. Session Replay records changes to the page's DOM and the user's interactions, and Logfire rebuilds them in a player. There is no video stream.

![The Session Replay player mid-playback, with a masked input field, an error marked on the timeline, and session and browser context in the side panel](https://pydantic.dev/assets/blog/frontend-observability-launch/session-replay-player.png)


Playback is synchronized with navigation, clicks, network requests and, if you turn it on, console output. Select a failed request and the player seeks to it. Every recording links to the spans from the same browser session in Live view.

Recording is the part to be careful with, so the defaults are restrictive:

- Rendered text, input values and images are masked before anything leaves the browser.
- Query strings and fragments are removed from captured URLs.
- Console capture is off.
- By default, the recorder samples 10% of sessions for full recording and keeps a bounded buffer for the rest. A captured JavaScript error or a call to `reportError()` triggers upload, and recordings must reach ten seconds by default. An HTTP error response on its own doesn't trigger a replay.

Masking doesn't cover everything. Some DOM attributes, stylesheet content and custom events can still expose sensitive data, so read the [privacy controls](https://pydantic.dev/docs/logfire/instrument/typescript/packages/browser/replay/) before you record a page with sensitive data on it.

If you need consent before recording, start with `autoStart: false`. Calling `stop({ discard: true })` ends a recording, but it can't recall data already sent.

The recorder is a separate package, `@pydantic/logfire-session-replay`, and it loads outside your initial bundle. Apps that don't record don't pay for it.

Session Replay is in early access. Turn it on under **Settings › Early access** on Growth and Enterprise, or [get in touch](https://pydantic.dev/contact) on Team. Team and Growth plans include 1,000 replay units per billing cycle. Additional units cost $4 per 1,000, billed from January 1, 2027.

## Also in early access

Two more pieces ship alongside Session Replay. Turn each one on under **Settings › Early access**.

- **Source maps.** Minified stack traces point into your bundle, not your code. [Upload source maps from CI](https://pydantic.dev/docs/logfire/instrument/browser-source-maps/) and Logfire resolves browser exceptions to the original file, function and line at ingest. Enable **Browser source maps**.
- **Content Security Policy monitoring.** Send CSP violation reports from the browser to Logfire and see which pages and resources triggered them in a **Security** tab, in report-only or enforced mode. Enable **Frontend Content Security Policy violations**. It's available on Logfire Cloud.

## Built on OpenTelemetry

`@pydantic/logfire-browser`, part of the [Logfire JavaScript SDK](https://pydantic.dev/articles/js-sdk-launch), is built on the OpenTelemetry web SDK and its fetch and document-load instrumentations. Web Vitals arrive as spans named `web_vital.lcp`, `web_vital.inp`, `web_vital.cls`, `web_vital.fcp` and `web_vital.ttfb`, and as histograms for charts and alerts. The browser session is the standard `session.id` attribute. Trace context reaches your backend the way it does between any two services.

So there's no separate event model for the frontend. If you can query a span, you can query a page load.

## What's next

### Coming soon

**Grouped browser errors.** Logfire already captures uncaught errors and unhandled promise rejections in browser traces. We plan to use exception fingerprints to group recurring failures into Issues, so teams can track a problem across releases.

### Good to know

- **It's for browsers.** Mobile apps can send OpenTelemetry traces to Logfire, but the Frontend page, Core Web Vitals and replay are for web applications.
- **Some signals depend on the browser.** Long Animation Frame reporting is opt-in and Chromium-only. Per-navigation Web Vitals require `rum.webVitals.reportSoftNavs: true` and Chromium 151 or newer. The browser must detect the navigation. Firefox and Safari report document-level measurements.
- **Early access can still change.** For Session Replay, source maps and CSP monitoring, the API, ingest and UI can still move.

## Getting started

Open **Frontend** in your project's sidebar and select **Create application**. Frontend is on for every plan. Session Replay, source maps and CSP monitoring are in early access: turn them on under **Settings › Early access** on Growth and Enterprise, or [get in touch](https://pydantic.dev/contact) on Team.

- **Read the docs.** [Frontend](https://pydantic.dev/docs/logfire/observe/frontend/), [Session Replay](https://pydantic.dev/docs/logfire/observe/session-replays/) (early access) and the [browser SDK](https://pydantic.dev/docs/logfire/instrument/typescript/packages/browser/).
- **Tune what you collect.** [Browser performance](https://pydantic.dev/docs/logfire/instrument/typescript/packages/browser/performance/) covers Web Vitals, resource timing and Long Animation Frames.
- **See the product pages.** [Frontend Observability](https://pydantic.dev/logfire/frontend-observability) and [APM](https://pydantic.dev/logfire/apm), which covers the backend side of the same traces.

Put it on one page this week, the one your users complain about. If something's missing, tell us on [GitHub](https://github.com/pydantic/logfire/issues) or through [contact](https://pydantic.dev/contact).
