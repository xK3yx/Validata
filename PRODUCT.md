# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

People with a startup or product idea who want an honest read before they build. Two groups, equally: first-time founders and students with little startup knowledge, and builders who have shipped before and want a fast, blunt read. Plain language by default, with the numbers and detail available to anyone who wants them.

## Product Purpose

Validata turns a one-paragraph idea into a grounded report. The report covers:
- how the idea compares with real companies that tried something similar, and with other ideas checked on Validata;
- which existing startups and established brands resemble it, with their strengths, weaknesses and, for the ones that shut down, what went wrong;
- where in the world it would likely do best, plus how it fits the founder's own country and who leads there;
- specific changes worth making, each tied to a finding.

Success: the founder leaves knowing where their idea stands against reality, who they're up against, where to launch, and what to change next.

## Positioning

The comparison is grounded in reality, not the model's opinion. Look-alikes and outcomes come from the public Y Combinator company directory (status: active, acquired, public, shut down) and live web search. Market fit comes from World Bank open data. The score is built from visible parts, each showing its evidence.

## Operating Context

- No accounts. History and the daily limit are tied to the browser (an X-Client-ID), with 5 free checks per day and a per-IP hourly cap.
- Reports can be shared by public link and exported as PDF.
- Existing features stay: head-to-head comparison of two ideas, refinement (re-check after changes), competitor deep dive, and a follow-up chat.
- AI: Groq (default `openai/gpt-oss-120b`, configurable). Research: Serper (optional).
- Also a portfolio project; its reasoning must be explainable by its author.

## Capabilities and Constraints

- Must run with one `docker compose up` on a fresh Windows PC. The native `better-sqlite3` module is removed in favour of Node's built-in SQLite.
- Stack stays Node/Express + React (upgrade in place).
- The "compared with other Validata ideas" tab stores only score, industry and country per idea, never the idea text. It shows a percentile only once at least 50 ideas are behind it (the idea's industry first, else all ideas).
- English.

## Evidence on Hand

No user numbers, testimonials or outcome data from Validata itself exist; none may be invented. External data: YC directory (via the yc-oss daily JSON), World Bank World Development Indicators (CC BY 4.0, attribution required), Serper search results.

## Product Principles

1. Reality before opinion: show what happened to companies like yours before what the AI thinks.
2. Every claim has a source the founder can click.
3. Honest over encouraging: a weak idea gets a clear read and a way forward.
4. Every finding leads to something to do.
5. Plain words first, depth on demand.
