<div align="center">

# Formwell

### Self-hosted drag-and-drop form builder with zero dependencies

Built on Node.js and SQLite. No WordPress, no database server, no monthly fees.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Try_it_now-6d5dfc?style=for-the-badge)](https://formwell-demo.onrender.com/demo)
[![Buy on Gumroad](https://img.shields.io/badge/Buy_on_Gumroad-From_%2439-ff90e8?style=for-the-badge)](https://formwellapp.gumroad.com/l/mpsgks)

**[▶ Try the live demo](https://formwell-demo.onrender.com/demo)** (no sign-up) &nbsp;·&nbsp; **[🛒 Get Formwell on Gumroad](https://formwellapp.gumroad.com/l/mpsgks)** (Standard $39 / Agency $99, one-time)

**[Cost comparison: Formwell vs Typeform, Jotform, and Tally](comparisons/vs-typeform-jotform.md)**

<img src="assets/cover.png" alt="Formwell: self-hosted form builder" width="100%">

</div>

---

## Why Formwell

- **Zero dependencies.** No npm install, no PHP, no Docker required. Download, run `node server.js`, set a password.
- **Node.js only.** Requires Node.js 22.13 or newer; Node 24 LTS is recommended. Runs on your computer or any server or host that can run Node.js.
- **One SQLite file.** Everything is stored in a single local file, `data/formwell.db`, plus an uploads folder. No database server, and your responses stay on your own server.
- **No WordPress.** Most popular form builder scripts are WordPress plugins. Formwell runs anywhere Node.js runs and embeds into any website.
- **One-time purchase.** Pay once for a license. No monthly subscription.

## See it in action

| Drag-and-drop builder | Quiz result with score and answer review |
|:---:|:---:|
| <img src="assets/builder-editor.png" alt="Formwell drag-and-drop builder" width="100%"> | <img src="assets/quiz-result.png" alt="Quiz result screen" width="100%"> |
| Build multi-page forms by clicking or dragging fields onto the canvas, with conditional logic and calculation fields. | Scored quizzes with points per answer, a pass mark, a result message and a correct-answer review. |

| Payment form with price options | The same quote form in Spanish |
|:---:|:---:|
| <img src="assets/payment-form.png" alt="Payment form with ticket price options" width="100%"> | <img src="assets/quote-spanish.png" alt="Multi-page quote form in Spanish" width="100%"> |
| Payment fields with price options and a quantity, a running total, and pay later or Stripe Checkout. | 7 languages built in: buttons, errors and payment labels translate automatically, and respondents pick a language from a menu. |

> The screenshots above are from the public demo, which runs in demo mode and resets every 30 minutes.

**Try it yourself:** [formwell-demo.onrender.com/demo](https://formwell-demo.onrender.com/demo). Fill out the demo forms and use the builder without signing up.

## Features

**Builder**
- Drag-and-drop builder with 21 field types
- Multi-page forms with a progress bar
- Conditional logic: show fields only when they're needed
- Calculation fields for live estimates and totals

**Forms you can build**
- Contact, feedback and registration forms
- Multi-page quote requests with conditional fields and live estimates
- Scored quizzes with pass marks, result messages by score and answer review
- Payment forms with Stripe Checkout or pay later
- Long applications people can save and finish later through a private resume link

**Payments (optional)**
- Fixed price, price options the respondent picks, or an amount from a calculation field; an optional quantity field can multiply the price, in 28 currencies
- Card payments go through Stripe Checkout on Stripe's hosted page, so card details never touch your server
- Bring your own Stripe account; Stripe's fees apply and Formwell takes no cut
- Without Stripe, offer "pay later" (bank transfer, cash or invoice) with your own instructions

**Design and languages**
- The Aurora design plus 5 more themes, with your logo and fonts
- 7 languages: English, Spanish, French, German, Portuguese, Italian and Dutch
- Translate your own titles, labels, options, messages and quiz results side by side in the Languages tab

**Responses and integrations**
- Responses list with CSV export; print a single response or save it as PDF from the browser
- Analytics: views, starts, conversion and breakdowns
- Optional email via your own SMTP server: a notification for each response, respondent confirmations, and receipts when a card payment is confirmed
- Webhooks send each response as JSON to a URL, optionally signed with HMAC-SHA256, for Zapier, Make, n8n or your own server, with a delivery log per form
- Embed any form on any website with an auto-resizing script or a plain iframe; hidden fields can be filled from the URL (for example `?utm_source=newsletter`)

## How it compares

Quform and FormCraft are two of the best-selling form builders on CodeCanyon, and both are WordPress plugins. Facts about them come from their CodeCanyon listing pages.

| | **Formwell** | Quform | FormCraft |
|---|---|---|---|
| Platform | Node.js 22.13+, no WordPress | WordPress plugin (WordPress 5.2 or later) | WordPress plugin |
| Price | $39 Standard, $99 Agency (one-time) | $34 Regular License | $25 Regular License |
| Database | One local SQLite file, no database server | Stored by WordPress | Stored by WordPress |
| Drag-and-drop builder | Yes | Yes | Yes |
| Multi-page forms | Yes, with progress bar | Yes | Not stated on listing |
| Conditional logic | Yes | Yes | Yes |
| Calculations | Calculation fields | Not stated on listing | Math formulas |
| Payments | Built in: Stripe Checkout or pay later | Not stated on listing | Through add-ons (payment gateways) |
| Quiz scoring | Built in: points, pass mark, answer review | Not stated on listing | Not stated on listing |
| Multiple languages | 7 languages built in | Multilingual forms using WPML | Not stated on listing |
| Save and continue later | Yes, private resume link | Not stated on listing | Not stated on listing |
| Analytics | Views, starts, conversion, breakdowns | Not stated on listing | Views, submissions, conversion |
| Right-to-left languages | Not included | RTL support | Not stated on listing |
| Use for many clients | Agency license ($99) covers any number of a freelancer's or agency's clients | No "Unlimited" or "Developer" license for multiple sites | One installation; multi-site add-on for WPMS |

"Not stated on listing" means the feature isn't mentioned on the listing page. It doesn't prove the product lacks it.

**Free self-hosted options exist too.** If free and open source matters most to you, Formbricks (AGPLv3, survey-focused), HeyForm (self-hosted with Docker, MongoDB and Redis) and Formloom (MIT, one Node process with one SQLite file) are worth a look. Formwell is a paid product for people who want a polished design out of the box, simple setup with no Docker or database server, and payments and quiz scoring built in, for a one-time price.

## Pricing and licenses

| License | Price | What it covers |
|---|---|---|
| **Standard** | **$39** one-time | One installation, for yourself or for one client, with any number of forms. A separate copy on your own computer for development or testing is allowed, as long as it isn't used to collect real responses for another project or client. Each additional client, project or separate installation needs another Standard license or an Agency license. |
| **Agency** | **$99** one-time | One freelancer or one agency may install, modify and run Formwell for any number of their own clients and projects. |

You may charge a client for setting up, customizing or hosting Formwell for them, and the client may use that installation for their own forms. The client may not receive the source code to reuse, copy to other projects or pass on. You may not resell, share or redistribute the source code or a modified version of it, and you may not offer Formwell itself as a hosted service to others.

**[Get Formwell on Gumroad →](https://formwellapp.gumroad.com/l/mpsgks)**

### What you get after buying
A zip file with the full Formwell source code, the drag-and-drop builder, `SETUP.md` (a step-by-step setup guide), `README.md`, `CHANGELOG.md`, `LICENSE.txt` and automated tests (`npm test`). Two sample forms with sample responses are created on first start so you can see how it works, and you can delete them.

## FAQ

**What do I need to run Formwell?**
Node.js 22.13 or newer (Node 24 LTS is recommended) on your computer or any server or host that can run Node.js. There is no WordPress, PHP, database server, npm install or paid service. Formwell has no dependencies, and everything is stored in one local SQLite file (`data/formwell.db`) plus an uploads folder.

**Can I try it before I buy?**
Yes. The [live demo](https://formwell-demo.onrender.com/demo) lets you fill out demo forms and use the builder without signing up. Some things are limited in the demo: settings, passwords and backups are locked, no emails or webhooks are sent, and the demo payment form uses pay later only, so no card is charged. The demo resets every 30 minutes.

**Can I take payments with my forms?**
Yes, payments are optional. A payment field can use a fixed price, price options, or an amount from a calculation field, and an optional quantity field can multiply the price, in 28 currencies. Card payments go through Stripe Checkout; you need your own Stripe account and keys. Without Stripe, a payment field can offer "pay later".

**Does Formwell send emails?**
Yes, if you want it to. Email is off by default and needs an SMTP server login (host, port, username, password). Without SMTP, responses are still saved and webhooks still work.

**Can I send responses to Google Sheets, Zapier, Make or n8n?**
Each response can be sent as JSON to a webhook URL, optionally signed with HMAC-SHA256, which works with Zapier, Make, n8n or your own server. There is no built-in Google Sheets integration, so connect Sheets through a webhook service such as Zapier, Make or n8n. You can also export responses as CSV.

**Can I embed forms on my website?**
Yes. Each form has its own public link, and you can embed it on any website with an auto-resizing script or a plain iframe.

**Where can I host Formwell so other people can fill in my forms?**
Run it on a server or hosting service that supports Node.js, start it with `HOST=0.0.0.0`, and put it behind HTTPS, for example with a reverse proxy such as Caddy or nginx. Use a strong admin password.

**Are there any limits I should know about?**
There is no built-in Google Sheets integration (use webhooks instead), and right-to-left languages are not included. Uploaded files and signatures are not kept when a respondent saves progress to finish later.

## About this repository

This repository is the **public showcase** for Formwell. It contains documentation and screenshots only, **not the source code**. The full Formwell source code is available with a license on Gumroad.

<div align="center">

### [▶ Try the live demo](https://formwell-demo.onrender.com/demo) &nbsp;&nbsp;·&nbsp;&nbsp; [🛒 Buy Formwell on Gumroad](https://formwellapp.gumroad.com/l/mpsgks)

</div>
