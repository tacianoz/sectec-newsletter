# Monthly Workflow

This document describes the end-to-end process for producing and sending each monthly issue of *This Month in Brazilian Science, Tech & Innovation*.

---

## 1. Throughout the month — gathering material

Keep a running notes file (or Google Doc, or Obsidian, or wherever) called something like *"SECTEC Brief — next issue"*, organised by section. Whenever you read something during the month that might belong in the next issue, drop a one-line note and a link.

**Sources to monitor:**

- **Brazilian press in Portuguese**: Núcleo, Folha de Ciência, JOTA (regulatory), Brazil Journal (tech deals), Estado de S. Paulo science section
- **Brazilian institutional**: MCTI, FINEP, FAPESP, Embrapa, AEB, Fiocruz, Ministério da Saúde
- **Google Alerts in Portuguese**: set up for terms like *"FINEP edital"*, *"AEB lançamento"*, *"semicondutor Brasil"*, *"MCTI anuncia"*. Portuguese alerts catch news that never reaches English aggregators — this is your structural advantage.
- **Indian press**: Mint, Hindu BusinessLine, MoneyControl tech, Inc42, MediaNama (digital policy)

The goal is to arrive at editing day with at least 8–10 candidate items, of which you'll pick the strongest 4 for "From Brazil" and the most important one for "The Big Picture".

---

## 2. Editing day — composing the issue

Set aside ~90 minutes on a fixed day each month (suggestion: first Tuesday).

### 2.1 Open the editor

1. Open `editor/index.html` in Chrome or Edge
2. Click **"Carregar"** and select the previous month's `issues/00X/issue.json`
3. Update the issue number and date at the top

### 2.2 Write each section

Work top to bottom. The recommended order is actually:

1. **From Brazil** items first (concrete, easiest to draft from your notes)
2. **The Big Picture** (the single anchor item)
3. **Upcoming** (mostly assembled from your calendar)
4. **Through a Brazilian Lens** (the editorial observation — needs your most focused thinking)
5. **Editor's Note** last (now that you know what's in the issue, you can write the opening paragraph that frames it)

### 2.3 Voice and tone

- Write in Indian English professional register: slightly more formal than US email-newsletter style, full sentences, latinate vocabulary acceptable
- Use **first person** for the Editor's Note and the Lens. Use **third person** for everything else.
- **Always** explain Brazilian acronyms on first mention: *"FINEP (Brazil's federal innovation agency)"*, *"Embrapa (the country's agricultural research corporation)"*
- **Always** convert Brazilian financial figures with USD equivalents: *"R$ 23 billion (roughly USD 4.5 billion)"*
- **Never** assume the reader has Brazilian context. Compare programmes to Indian equivalents when useful: *"comparable in ambition to the India AI Mission"*
- **Avoid**: words like *"vibrant"*, *"exciting"*, *"unleash"*, *"vision"*, *"future-ready"*. They are filler.
- **Avoid**: clichés about Brazil (carnival, football, Amazon as backdrop). This is a serious newsletter for a serious audience.

### 2.4 The "so what" test

Every item in "From Brazil" must answer: *why does this matter to someone in Bangalore?* If it doesn't, replace it.

Items that pass the test usually:

- Open a concrete cooperation opportunity (joint call, MoU, mission)
- Have a direct Indian parallel (semiconductors, DPI, biotech, space)
- Affect a sector where Indian firms are active in Brazil
- Reveal a Brazilian capability that would be useful to know about

Items that fail the test usually:

- Are domestic Brazilian politics with no international reading
- Are routine bureaucratic announcements
- Are vanity items about embassy events

---

## 3. Export and send

### 3.1 Save the source

Click **"Salvar JSON"** and save as `issues/00X/issue.json`. This is your archive — you'll reload it next month as a starting point.

### 3.2 Generate the email

Click **"Baixar .eml (Outlook)"**. A file called `newsletter_issue_00X.eml` will download. Move it to `issues/00X/issue.eml`.

### 3.3 Generate the archive PDF

Click **"Exportar PDF"**. In the print dialog, choose "Save as PDF" as destination. Save as `issues/00X/issue.pdf`.

### 3.4 Send

1. Double-click the `.eml` file. It opens in Outlook as a draft.
2. Open `contacts/contacts.xlsx`, select column B (E-mail) entirely, copy.
3. In the Outlook draft, paste into the **BCC** field (never To, never CC).
4. Add a subject line. Suggested format: *"This Month in Brazilian Science, Tech & Innovation — Issue #00X"*.
5. **Important**: if your contact list exceeds 100 recipients, split into batches of ~80. Outlook and most corporate mail servers throttle larger sends.
6. Send.

### 3.5 Commit to the repo

```bash
cd sectec-newsletter
git add issues/00X/
git commit -m "Issue #00X — [Month Year]"
git push
```

---

## 4. After sending

### 4.1 Process unsubscribes

Watch your inbox for replies with UNSUBSCRIBE in the subject line. For each:

1. Open `contacts/contacts.xlsx`
2. Find the sender's row, delete it
3. Reply briefly: *"Done. Thank you for having read us."*
4. At the end of the day, commit the updated file:

```bash
git add contacts/contacts.xlsx
git commit -m "Remove unsubscribed contacts after issue #00X"
git push
```

### 4.2 Process suggestions and feedback

The newsletter explicitly invites suggestions. When you receive them:

- File good story ideas in your "next issue" notes file
- Reply personally to substantive feedback — this is how you build a relationship with your most engaged readers, who eventually become your most valuable distributors

### 4.3 Add new subscribers

When someone asks to be added:

1. Open `contacts/contacts.xlsx`
2. Add a new row with their name, email, institution
3. Commit

---

## 5. Quarterly review

Every three months, take 30 minutes to review:

- **Open rate proxy**: how many replies/forwards/conversations the newsletter is generating
- **Section health**: is "Through a Brazilian Lens" still your most distinctive section, or has it become formulaic?
- **Source pipeline**: are your monitoring sources still producing enough material, or do you need to add new ones?
- **Format fatigue**: should you experiment with rotating sections (e.g., a "Voice from the field" guest paragraph in place of the Lens once a quarter)?

Consistency matters more than perfection — but stagnation kills newsletters faster than mistakes.
