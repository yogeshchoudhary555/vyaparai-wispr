# VyaparAI — Voice-First Hisab Agent for Kirana & Pharmacy Shops

VyaparAI is a working voice-first prototype for India. A shopkeeper runs the
shop's daily accounts by speaking — in Hindi or Hinglish — instead of typing,
tapping through menus, or filling forms. One core flow works end to end:
**speak a command → the agent understands it → the khata (credit ledger),
payment matching and daily summary update → the agent replies, and speaks the
reply back when the input was voice.**

Built for the Scaler × Wispr Flow hackathon, Round 2.
Theme: **Livelihoods and small business**. This is an extension of the Round 1 idea.

Live demo: https://yogeshchoudhary555.github.io/clickcraft-demos/vyaparai/

## Run it (one command)

```bash
docker compose up --build
```

Then open http://localhost:8080

No secret keys, no accounts, no paid services. The app is a single static
HTML file with simulated demo data; it works fully offline after load
(voice input uses the browser's built-in Web Speech API in Chrome).

Alternative without Docker: open `index.html` in Chrome, or serve it with
`python3 -m http.server 8080`.

## Try the voice flow

1. Open the app in Chrome and tap the 🎤 mic button.
2. Say: **"हरीश को डेढ़ हजार उधार"** (Harish ko dedh hazaar udhaar —
   "Give Harish fifteen hundred rupees on credit").
3. The agent adds ₹1,500 to Harish Chandra's khata (₹2,340 → ₹3,840),
   updates the day's totals, and speaks the confirmation back in Hindi.

Typed commands work the same way, in Hindi (Devanagari), Hinglish, or mixed:

- `Ramesh ko do sau udhaar` — add ₹200 credit
- `Sunita ne 150 diye` — record a ₹150 repayment
- `aaj ka hisaab` — today's full summary
- `payment check 999` — verify a claimed UPI payment (catches the fake one)
- `udhaar kis kis ka baki hai` — who still owes money
- `expiry wali items` — medicines expiring soon

## What it does

- **Voice khata (credit ledger):** add credit and record repayments by
  speaking. Hindi number words are parsed correctly, including compound
  amounts: एक हजार दो सौ = 1200, डेढ़ हजार = 1500, ढाई हजार = 2500,
  डेढ़ सौ = 150.
- **UPI settlement ↔ bill matching:** every incoming UPI payment is matched
  against the day's bills. Payments with no bill are flagged; a screenshot
  claim with no matching settlement (the ₹999 demo case) is caught as fraud.
- **Daily summary:** money in, credit given, credit recovered, total
  outstanding, and items expiring this week — computed live from the ledger.
- **Expiry watch:** pharmacy stock sorted by days to expiry, with clear
  warnings for items expiring within a week.
- **Spoken replies:** when the shopkeeper speaks, the agent answers aloud
  (hi-IN speech synthesis), so the whole loop works hands-free at the counter.

## How the voice flow works

1. The mic button starts the Web Speech API (`hi-IN`) with interim results
   shown live in the input box.
2. Devanagari speech is normalized to Hinglish tokens (हरीश → Harish,
   डेढ़ → dedh, हजार → hazaar), and Devanagari digits are converted.
3. A Hindi amount parser handles digits, number words, multipliers
   (sau/hazaar/lakh) and fractions (dedh = 1.5, dhai = 2.5), so compound
   spoken amounts like "एक हजार दो सौ" become 1200.
4. The command updates the in-memory ledger; all panels re-render; the
   affected customer row flashes so the change is visible.
5. The agent replies in chat, and speaks the reply when input was voice.

## Tech

- Single-file HTML/CSS/JavaScript app (`index.html`) — no build step.
- Web Speech API for Hindi speech recognition; `speechSynthesis` (hi-IN)
  for spoken replies.
- Docker: `nginx:alpine` serving the static file; `docker-compose.yml`
  for one-command startup.
- Demo data is simulated (a fictional shop, "Sharma Kirana & Medical
  Store"). No real customer or payment data is used.

## Project structure

```
index.html          # the entire app
Dockerfile          # nginx:alpine static server
docker-compose.yml  # one-command run: docker compose up --build
README.md           # this file
```

Team: ClickCraft Services · Rajasthan, India
