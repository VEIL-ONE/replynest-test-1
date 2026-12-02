# ReplyNest — GitHub upload pack

Prepared 1 Dec 2026 for Shavin. Upload the CONTENTS of this folder
(not the folder itself) to a new GitHub repo called `replynest`.

## What's in here

- `index.html` — ReplyNest Live itself (agency setup, listings/FAQs,
  live chat, Leads, Knowledge approvals, Go live checklist).
  Copied verbatim from `replynest-live-download.html` — already renamed,
  so no renaming needed.
- `demo.html` — the ReplyNest demo sales page (the AI self-learning
  receptionist demo with the Brain panel). Copied verbatim from
  `ai-chatbot.html`.
- `README.md` — this file. You can leave it in the repo or delete it;
  it does not affect the site.

## Upload steps

1. GitHub > New repository, name it `replynest`, Public, no README
   (or the upload will conflict).
2. Upload all three files from this folder (or just `index.html` and
   `demo.html`).
3. Settings > Pages > Build and deployment > Deploy from a branch >
   Branch: `main`, Folder: `/ (root)` > Save.
4. Wait a minute or two, then open:
   - Live: `https://<your-username>.github.io/replynest/`
   - Demo sales page: `https://<your-username>.github.io/replynest/demo.html`

## Honest limits — read before sharing this link

- GitHub Pages is static only. The version at that link does NOT save
  agencies or leads permanently — entries only last while the page is
  open, same as the downloaded file. It cannot take Stripe payments.
- The hosted ReplyNest Live in Muse is still the one that saves
  everything permanently. Use that one — not the GitHub link — for the
  Evolution Estates test load.
- Anyone with the GitHub link can open the Live dashboard, so do not
  treat it as a private admin area and do not load real agent data
  into it expecting it to be saved or private.
- The demo page (`demo.html`) is the one to show an estate agent.
  The Live dashboard (`index.html`) is the internal tool, not a
  sales page.

## Still not done — do not pitch this as live yet

- `replynest.co.uk` is still only in the Namecheap cart (£5.35 first
  year, £7.65/yr renewal) — not bought, needs a payment method.
- No Stripe products / payment links yet, and no live backend — so do
  not promise a live install on an agent's website or send a live
  payment link until the pilot has run.
