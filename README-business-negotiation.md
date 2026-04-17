# Business Negotiation — Claude Skill

A two-sided negotiation role-play coach. Claude plays one side of a deal (buyer or seller) while you play the other, using realistic pressure tactics and a structured debrief after every session.

---

## What it does

**Mode A: Live role-play**
Claude plays buyer or seller opposite you in a live negotiation. It stays in character, uses real tactics (anchoring, competing offers, strategic silence, walk-away threats), and reacts to your moves. After each session, you get a structured debrief covering what you did well, what you missed, and which tactics were used on you.

**Mode B: Negotiation prep**
Upload a scenario briefing and a planning template. The skill fills out your full negotiation plan — BATNA, walk-away price, target, concession ladder, counterpart analysis, opening strategy, and persuasive arguments — based on your scenario documents.

---

## Deal types covered

| Deal type | Claude's typical role | Common tactics used |
|---|---|---|
| Real estate | Seller's agent or Buyer | Competing offers, urgency, anchoring high |
| B2B SaaS / product | Account Executive or Procurement | ROI framing, contract length leverage, discount scarcity |
| Salary / job offer | Hiring manager or Candidate | Budget ceiling, comp bands, competing candidates |
| General deal | Flexible | Anchoring, bundling, walk-away signals |

---

## How to use

### Live role-play
Start with any of these phrases and Claude will set up a scenario:
- "I want to practice as a buyer in a SaaS deal"
- "Let's do a salary negotiation — I'm the candidate"
- "Role-play a real estate negotiation with me"
- "Simulate a deal, you pick the scenario"

Claude will post a **Scene Card** with deal context, your position, and Claude's hidden position, then the negotiation begins.

Type `debrief` at any point to end the session and get feedback.

### Negotiation prep
Upload two files:
1. Your scenario briefing (PDF or text)
2. A planning template

Claude will read both and fill out the full plan on your behalf, flagging any strategic risks or information you must not reveal.

---

## Debrief format

After each session Claude produces:

- **Outcome** — deal reached, no deal, or ongoing
- **Your strengths** — specific things you did well
- **Areas to sharpen** — missed opportunities or weak moves
- **Key moments** — 1-2 turning points and why they mattered
- **Tactics Claude used on you** — named and explained
- **If you'd played it differently** — alternative moves you could have tried

---

## Tactics library

The skill includes a full tactics reference covering:

- Anchoring and anchoring with justification
- The flinch
- Competing offer / social proof
- Fake deadline / urgency
- Budget ceiling
- Strategic silence
- The nibble
- Package trade
- Walk-away signal
- Good deal / bad deal framing

---

## Installation

1. Download `business-negotiation.skill`
2. In Claude, go to Settings and open the Skills section
3. Upload the `.skill` file
4. The skill activates automatically when you mention negotiation, deals, or role-play

---

## Tips

- The more specific your scenario, the better the practice. Tell Claude the deal size, your constraints, and any background context.
- Use `debrief` early if you want mid-session feedback, then resume.
- Try switching sides after a session — playing the other role reveals how the tactics felt from the other side.
- For prep mode, the more detailed your briefing doc, the more precise the plan Claude produces.
