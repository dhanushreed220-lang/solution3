# Think Med Solutions — Website

A single-page marketing site for Think Med Solutions (Medical Billing & Revenue Cycle Management). Pure HTML/CSS/JS — no build step, no dependencies.

## Structure

```
index.html       # the entire site (markup + styles + interactivity)
vercel.json      # tells Vercel this is a static site
```

## Run it locally

Just open `index.html` in a browser, or serve it:

```bash
npx serve .
```

## Deploy to GitHub

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/think-med-solutions.git
git push -u origin main
```

(Optional) Turn on **GitHub Pages**: Repo → Settings → Pages → Deploy from branch `main` → `/ (root)`.

## Deploy to Vercel

**Option A — CLI**
```bash
npm i -g vercel
vercel
```
Follow the prompts (framework preset: "Other"). That's it — no build command needed.

**Option B — Dashboard**
1. Push the repo to GitHub (see above).
2. Go to vercel.com → **Add New Project** → import the GitHub repo.
3. Framework preset: **Other**. Leave build command empty, output directory as root.
4. Deploy.

## Things to connect before going live

- **Contact form**: currently shows a client-side "request received" confirmation only (no backend, since this is a static site). Wire it to a real service such as [Formspree](https://formspree.io), [Basin](https://usebasin.com), or a Vercel serverless function so submissions actually reach your inbox.
- **Booking CTA**: swap the "Book a Consultation" button's behavior for a scheduling tool (e.g. Calendly) if you want instant self-serve booking.
- **Resource downloads**: the checklist/guide cards currently link to the contact form ("Request a copy"). Replace with direct PDF download links once those documents exist.
- **Email/phone**: replace the placeholder email and phone number in the Contact section and footer with your real details.
- **Favicon/logo**: the current mark is a simple generated "TM" icon — swap in a real logo file if you have one.

## Notes on the design

- Colors, type, and the "claim ledger" hero widget were designed around the billing/RCM subject matter (claim codes, statuses, clean-claim rate) rather than a generic template.
- Fully responsive down to mobile, keyboard-focus visible, and respects `prefers-reduced-motion`.
