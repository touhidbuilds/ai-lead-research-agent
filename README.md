# AI Lead Research + Personalized Outreach Agent

An n8n automation that researches a company and drafts a personalized
outreach opener from real, verifiable hooks, instead of generic templates.

## What it does

1. Takes a company name / website as input
2. Researches the company's public pages
3. Extracts concrete hooks (services, recent work, positioning)
4. Drafts a short, personalized opener a human reviews before sending

A human always reviews and sends. The agent researches and drafts;
it does not send messages on its own.

## Status

- [x] Workflow built in n8n
- [ ] Tested on 3 real companies
- [ ] 60-second demo recorded
- [ ] Clean workflow export added (no credentials)

## Setup

Copy `.env.example` to `.env` and fill in your own keys locally.
Never commit `.env`. `.gitignore` already blocks it.

## Accuracy rule

Every claim in a drafted opener must trace back to a source the agent
actually found. If a result belongs to a founder's previous in-house
work, the agent must not present it as the company's agency result.
