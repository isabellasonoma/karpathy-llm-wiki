# WIKI.md

{This wiki's own schema. The skill reads it before every operation; where it conflicts with the skill's defaults, this file wins. Keep it short: rules and the reasons for them. The LLM proposes changes; the user agrees before they are made.}

## Purpose

{Why this wiki exists, in two or three sentences. Example: "Track the evidence on urban heat-island mitigation for a review article. The thesis is evolving; the wiki should make the strongest case against it as easy to find as the case for it."}

## Key questions

{The questions the wiki is meant to answer. wiki/overview.md is organized around them.}

- {Question 1}
- {Question 2}

## Scope

- In: {what belongs}
- Out: {what to ignore even when a source covers it}

## Ingest style

auto

{auto — compile straight away, then report takeaways. discuss — after triage, show takeaways and planned changes and wait for the user before compiling.}

## Entities worth tracking

{People, organizations, products, places, or datasets that get their own article even before they reach three mentions. Delete this section if not needed.}

## Conventions

{Local rules that override or extend the skill's defaults. Examples:}
{- Name entity articles by their short common name (e.g., `who.md`, not `world-health-organization.md`).}
{- Treat preprints as Disputed until a peer-reviewed source agrees.}
{- Also verify currency amounts (e.g., "$4.2M") against raw at compile time.}
