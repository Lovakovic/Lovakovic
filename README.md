# Dario Lovaković

I lead an engineering team at Graia. We build AI that picks up the phone, listens to what goes on in a contact center, and does the homework before a sales meeting.

<p align="center">
  <picture>
    <source media="(max-width: 1011px) and (prefers-color-scheme: dark)" srcset="./assets/call-phone-dark.svg">
    <source media="(max-width: 1011px)" srcset="./assets/call-phone.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/call-dark.svg">
    <img src="./assets/call.svg" alt="A phone call to a voice agent. The caller's voice goes over the phone line, through Yappling, to a speech model, and the answer comes back the same way.">
  </picture>
</p>

**Yappling** is the one in the picture: voice agents that answer calls and make them, on the phone and on the web, in real time.

**Scribe** is a quality platform for contact centers. It takes in calls, emails and chats, transcribes the calls, and scores all of it against what each customer has decided good looks like.

**Mia** is a pre-sales analyst. It listens to sales meetings, researches the prospect, reads the RFP and makes the deck.

All three are in production, and all three are still moving.

### Something of my own

I'm also working on making the whole software development cycle scale, the way the cloud did it for servers. Still private.

<p align="center">
  <picture>
    <source media="(max-width: 1011px) and (prefers-color-scheme: dark)" srcset="./assets/next-phone-dark.svg">
    <source media="(max-width: 1011px)" srcset="./assets/next-phone.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/next-dark.svg">
    <img src="./assets/next.svg" alt="A row of single marks grows into a wave and breaks off, unfinished.">
  </picture>
</p>

### Out in the open

Most of my work is in private projects. What you can look at:

- **Telephony fixes.** When I hit a bug in the open source underneath a voice agent, I send the fix upstream: [FreeSWITCH](https://github.com/signalwire/freeswitch/pulls?q=is%3Apr+author%3ALovakovic), [esl-lite](https://github.com/shimaore/esl-lite/pulls?q=is%3Apr+author%3ALovakovic), [node-libsamplerate](https://github.com/audiocodes/node-libsamplerate/pulls?q=is%3Apr+author%3ALovakovic).
- **[axiom](https://github.com/Lovakovic/axiom)**, a CLI that turned plain language into shell commands. I built it before Anthropic shipped Claude Code and retired it once they did. Right idea, wrong headcount.
- **[AutoVol](https://github.com/Lovakovic/AutoVol)**, my master's thesis: an AI agent that works through a memory dump with Volatility 3 and writes the report.

### Mostly with

TypeScript, NestJS, React and Postgres. WebSockets for live audio, FreeSWITCH and SIP for the phone side. Docker, Azure and GCP.

MSc in Information Security and Digital Forensics.
