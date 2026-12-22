<h1 align="center">Hyperbrowser - Cloud Browser Automation for AI Agents on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Hyperbrowser - cloud browser sessions, web agent automation, CAPTCHA handling, proxy rotation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Hyperbrowser on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup and Launch</h2>

<p align="center">
  <a href="https://eduartang.github.io/hyperbrowser/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance automation engineer who builds and maintains web scraping and AI agent pipelines for small clients. They have used Hyperbrowser for about eighteen months, mostly to run headless browser sessions that pull data and complete tasks on sites that are unfriendly to bots.

## Opening question

> Q: What does a normal day with Hyperbrowser actually look like for you?

Most mornings start with a few agent jobs already queued. The workflow I lean on is launching a session through the SDK, then opening the live session viewer in the dashboard to watch what the agent is doing in real time. If a page stalls or throws a CAPTCHA, I can step in, inspect DOM state, and adjust before the whole run fails.

## On the workflow

> Q: How do you start a new project or client job in Hyperbrowser?
​
I create a new project per client and store credentials in the project settings first. For each scraping or agent task I start a session with the session create endpoint, choosing the proxy region before anything else. Picking the proxy location up front saves me re-running jobs later when a target site blocks by geography.

> Q: What does the middle of a working session look like?

The middle is debugging. I keep the session viewer open and use the screenshot and console tabs to see what the agent sees. When a site changes layout, I pause the session, patch the extraction script, then resume against the same live browser context. That resume behavior is the single thing that keeps long runs from being flaky.

> Q: How do you finish a job and deliver results?

Finished jobs get their session data exported as JSON from the session detail page. I pull the extracted records into a small script that writes a CSV to the client folder. Before I close the session I always check the session logs tab for CAPTCHA events, because those are what I flag to the client in the delivery note.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Proxy rotation | worth learning early |
| Fingerprints | best kept at defaults |
| CAPTCHA solving | overrated for clean sites |
| Session reuse | underused by most teams |
| Live viewer | indispensable after month one |

## Closing question

> Q: What would you tell someone starting with Hyperbrowser today?

Set a default proxy region on day one, even for test jobs. The habit of mirroring production geography early means your first real client run matches what you tested locally. Also turn on session logging before you need it, because retro-fitting logs after a failed job is a waste of an afternoon.
​
## Notes

Hyperbrowser is a product of its respective owner. This page is an independent write-up of practitioner experience on Windows 10/11 and is not affiliated with or endorsed by the vendor.

<!-- m:907390ee9b -->

