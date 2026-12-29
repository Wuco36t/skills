---
name: website-legal-check
description: Use when the user wants a website or web app checked or fixed for legal risk before or after launch, for example "I don't want my site to get sued", privacy policy, terms and conditions, cookie policy, cookie consent, refund policy, GDPR, accessibility, fake reviews, unsupported claims or image copyright.
---

# Website Legal Check

## Core principle

Report only what you verified in the code, on the running site, or in an official source. This reduces legal risk; it is not legal advice and cannot promise there are no mistakes or no lawsuits. Say so in the report.

## 1. Collect facts first

Ask for whatever the code does not show. Never invent it.

- Legal business name, address, email, registration and VAT numbers
- Country of the business and countries of the customers
- What is sold, to consumers or businesses, and the real refund terms
- Services that receive visitor data, and any users under 16

A missing fact stays a visible `[TODO: ...]` and is listed in the report.

## 2. Audit, then ask

Check every row below and report the findings. Ask before changing, deleting or publishing anything.

| Area | Check |
|---|---|
| Privacy policy | Page exists, is linked in the footer, matches the data actually collected, processors, purposes, legal basis, retention, user rights, contact |
| Terms and conditions | Page matches what the site really offers |
| Cookie policy | Lists the cookies and storage seen in the browser, with purpose and lifetime |
| Cookie consent | Decide from what actually loads. In the EU, non-essential cookies and trackers need consent first: nothing loads before it, refusing is as easy as accepting, consent can be withdrawn |
| Refund policy | Matches real practice and mandatory consumer rights (EU online sales: usually 14-day withdrawal, with exceptions) |
| Form consent | Link to the privacy policy; separate unticked box for marketing |
| Data minimisation | Remove fields and collection with no stated purpose |
| Analytics | Which tools fire, what they send, whether they fire before consent |
| Third-party embeds | Video, maps, fonts, chat, payment, social: what they load and send |
| Accessibility | Target WCAG 2.2 AA |
| Alt text | Meaningful images described, decorative ones `alt=""` |
| Color contrast | Measured: 4.5:1 text, 3:1 large text and UI parts |
| Keyboard | Every form and control reachable and usable, visible focus, errors announced |
| Button labels | Say what happens; a paid order button says payment is due |
| Reviews | No invented or unverifiable testimonials, ratings or logos |
| Claims | Every "best", "#1", "guaranteed", number or certification has evidence |
| Business details | Visible and correct |
| Image copyright | Source and licence for each image, font and icon; unknown is a risk |
| Local laws | Check current official sources for the business and customer countries |
| Other risks | Children's data, email marketing, subscriptions, user content, regulated products, security of personal data |

## 3. Fix and verify

After approval, fix, then prove it: load the pages in a browser, record requests and cookies before and after consent, run an accessibility scan, and go through every form with the keyboard only. An automated scan does not cover all of WCAG.

## Report

1. Country and date of the check
2. Table: area, status (`pass`, `fixed`, `open`, `not checked`, `not applicable`), evidence
3. Missing facts
4. Points for a lawyer
5. Links to the official sources used

Never mark a row `pass` without evidence.

## Common mistakes

- Pasting a template policy that names services the site does not use
- Adding a cookie banner that does not block anything
- Deleting a review or claim without asking whether proof exists
- Quoting law from memory: rules change, so check the source
