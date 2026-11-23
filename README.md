# Gökhan Yetişken

## About Me

I am a Senior Software Engineer with 11 years of experience, based in Sarasota,
Florida. Most of my work has been enterprise applications in Java: backend
development, APIs, system integrations, and relational databases. At ILG
Technologies I build the systems US state bar associations use for admissions and
licensing, across more than 20 jurisdictions.

For the past year I have worked with AI agents and LLM applications, including an
AI-assisted development workflow for my own work and a harness for checking what
coding agents actually do.

## Personal Projects

### [drydock](https://github.com/gyetisken/drydock)

A harness around AI coding agents. I built it because an agent can make a test
suite pass without fixing the code, and its summary will not tell you. It runs
the agent through separate planning, implementation, testing, and review stages,
then verifies the result. A change that fails a check is reverted.

Python, FastAPI, Claude Code CLI, git worktrees, headless Chrome. Around 2,700
tests.

### [LeedIQ](https://leediq.com)

A SaaS application for pool builders in Florida. It finds homes that recently
sold and have no pool yet, so a builder can mail them an offer. Each morning it
collects property records from five county sources and removes duplicates by
parcel ID. Where the county and permit data are silent, it sends the satellite
image to Claude and gets back a yes or no with a confidence score.

Next.js, TypeScript, PostgreSQL, Drizzle, Stripe, Lob, Anthropic API.

### [Xvoria](https://xvoria.com)

A SaaS application for countertop fabricators. Their customers design a
countertop in 3D in the browser, cut openings for sinks, and watch the price
change. I built the 3D editor and the multi-tenant backend. It reads and writes
DXF, because the shop floor runs on CAD.

Next.js, TypeScript, NestJS, PostgreSQL, Three.js, Playwright.

### [rulecheck](https://github.com/gyetisken/rulecheck)

Reads short-term rental regulations and turns them into structured data. Five US
cities all require a licence and all write it differently, so I wanted them in
one table. A model extracts each requirement with its source sentence, then a
second pass maps those onto 17 shared identifiers. A rule it cannot settle is
reported as unknown rather than guessed.

Python, FastAPI, Pydantic, Anthropic API.

## Professional Experience

### System Integrations

Two systems from different vendors had to exchange bar applications and
documents, with no shared vocabulary. I built a 5,000-line canonical JSON Schema
and a tag-driven mapping layer that turns each jurisdiction's forms into one
shape, so adding a jurisdiction needs no new code. Three jurisdictions are live
and six more are mapped. I also led the NCBE integration engine for XML exchange
across 20+ schemas.

### Event-Driven Processing

We replaced a five-minute polling job with event-driven tasks, and the new speed
exposed a race condition the delay had been hiding. I redesigned the attachment
flow to retry safely and put it behind per-flow toggles. The final load test ran
100 of 100 messages in 44 seconds.

### Java Application Modernization

I moved legacy applications from Java 8 to Java 17 across 124 files, including
Struts, Spring, Jakarta EE, and Tomcat. The hard part was a core search that
silently returned nothing afterwards, because a new framework security
restriction was dropping the request.

### Financial Reporting and Payments

The general-ledger export was a thousand lines of hard-coded mappings, so every
accounting change needed a release. I replaced it with a rules engine and an
admin screen with zero-balance validation. I also own the Authorize.Net payments,
refunds, and reconciliation.

### AI-Assisted Development

I built an AI-assisted development workflow with Claude Code and Model Context
Protocol (MCP) for ticket analysis, first-draft fixes, code review, and
Playwright testing. Agents work on separate branches, a change must build and
pass review before it reaches me, and nothing goes out without my approval.

## Technologies

**Languages:** Java, Python, TypeScript, SQL

**Backend and data:** Spring, Jakarta EE, Struts, NestJS, FastAPI, REST, SOAP, mTLS, PostgreSQL, MySQL, Google Cloud, Docker

**Frontend:** React, Next.js, Three.js

**AI and testing:** Claude Code, Anthropic API, Model Context Protocol (MCP), AI agents, Playwright, pytest, Vitest

## Contact

gyetisken@gmail.com · [LinkedIn](https://linkedin.com/in/gokhanyetisken)
