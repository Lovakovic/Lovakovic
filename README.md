# Dario Lovaković

I lead an engineering team at Graia. Two of us run three AI products in production.

## What we ship

**Scribe**, a quality platform for contact centers. It pulls calls, email and chat straight
out of CCaaS platforms, transcribes them on our own pipeline with audio preprocessing, and
scores them against quality indicators each tenant defines: scale types, weights,
contribution modes, and routing rules that send incoming traffic to the right domain
automatically. It came to us as a proof of concept in March 2026, which is where the idea
was proven. Since then: domains as first-class containers, per-tenant API key custody, data
retention and PII deletion, recording sampling for cost control, super-admin limits and
throttling, a documented public API, empathy assessment, agent comparison analytics. 142
database migrations later, the UI is in 9 languages and the AI evaluation output in about
20. It runs on Azure (Container Apps, VNet-only Postgres, Key Vault) behind a 10-stage
CI/CD pipeline we built ourselves, and went horizontally scalable across an 11-phase
multi-replica refactor. The migration to Azure was a zero-incident cutover.

**Yappling**, real-time AI voice agents over telephony and the web. Inbound and outbound
calls, a website widget, live transcripts, multi-tenant, sub-200ms audio path. OpenAI
Realtime and Gemini Live behind one provider layer, Twilio, Vonage and SIP/FreeSWITCH
underneath. In production on GCP.

**Mia**, a pre-sales analyst. It listens to real sales meetings (transcription and
diarization, multilingual), researches prospects on the web, parses RFP documents and
generates finished decks. Idea to production February to June 2026, live on Azure since
April.

No dedicated DevOps on any of it, so architecture, planning, code, review, CI/CD, cloud
infrastructure and production operations are all ours. Zero production incidents across the
three. All of it still moving.

## Before that

**axiom**, a high-autonomy CLI that turned natural language into shell commands. I built it
before Anthropic shipped Claude Code and retired it once they did. Right idea, wrong
headcount.

## Stack

TypeScript throughout. NestJS and Node, React, Postgres. WebSockets for real-time audio,
FreeSWITCH and SIP for telephony. Azure and GCP, Docker.

MSc in Information Security and Digital Forensics.
