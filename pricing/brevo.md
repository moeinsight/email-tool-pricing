# Brevo

Retrieved 2026-12-07 (Asia/Shanghai) from Brevo's public pricing catalog:

- [brevo.com/pricing.md](https://www.brevo.com/pricing.md)
- [pricing-backend.brevo.com/public/pricing/api/plans/all](https://pricing-backend.brevo.com/public/pricing/api/plans/all)
- Human page: [brevo.com/pricing](https://www.brevo.com/pricing/)

The markdown catalog says it was generated on 2026-09-29. The JSON API was fetched on 2026-12-07. USD email tiers in the two sources match. Figures below are taken from the API. Yearly amounts are **annual totals**, which is how Brevo publishes them, not a monthly rate.

Brevo does not price paid email plans as a subscriber ladder. Paid plans are a **base plan price plus a stairstep email-credit charge** for a monthly email volume. Each volume tier also has a contact limit.

## How the total is built

The "plan total" column is the published base price plus the published email-credit charge for that volume. It is not a guess.

Brevo's own catalog defines the Professional entry price that way. The public page lists Professional at **$499 per month** or **$5,389 per year**. That is the $350 monthly base ($3,780 per year) plus the first credit tier, 1–150,000 emails, at $149 per month ($1,609 per year).

Starter and Standard include the first credit tier (1–5,000 emails) at $0, so their entry prices are the base prices: **Starter $9/month or $97/year**, **Standard $18/month or $194/year**. Higher volumes add the credit charge for that band only. The charge is stairstep: the 10,001–15,000 band costs its own listed amount, not the sum of every band below it.

The catalog also lists other add-ons (logo removal, extra seats, sales seats, web push, landing pages, a `PRO_FEES` record). Those are **not** in the totals below. The public Starter and Standard prices match the base prices alone, and the public Professional price matches base plus the first email-credit tier, without the separate $109 `PRO_FEES` record.

Yearly totals do not always equal "monthly × 12 × 0.9" to the cent. The API's yearly field is the number used here. The catalog says a 10% yearly discount applies where it applies. Do not recompute it.

## Free plan

From Brevo's help article [What are the limits of the Free plan?](https://help.brevo.com/hc/en-us/articles/208580669-About-Brevo-pricing-plans), retrieved the same day:

| | |
| --- | --- |
| Price | $0, no time limit |
| Emails | 300 per day. Unused sends do not roll over. A campaign larger than 300 contacts delivers 300 per day until you resend the rest. |
| Contacts stored | Up to 100,000 |
| Automation entries | Up to 2,000 unique contacts can enter active automations |
| Users | 1 |
| Branding | "Sent with Brevo" stays on the email |

## Starter

Base price: $9 per month, or $97 per year. One marketing seat. Removing the Brevo logo is a separate $12/month add-on on this plan ($129.60 per year) and is not in the table.

| Monthly emails | Contact limit | Email-credit charge, monthly | Email-credit charge, yearly total | Plan total, monthly | Plan total, yearly |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1–5,000 | 500 | $0 | $0 | $9 | $97 |
| 5,001–10,000 | 1,500 | $8 | $86 | $17 | $183 |
| 10,001–15,000 | 2,500 | $16 | $173 | $25 | $270 |
| 15,001–20,000 | 500,000 | $23 | $248 | $32 | $345 |
| 20,001–30,000 | 500,000 | $30 | $324 | $39 | $421 |
| 30,001–40,000 | 500,000 | $37 | $400 | $46 | $497 |
| 40,001–50,000 | 500,000 | $47 | $508 | $56 | $605 |
| 50,001–60,000 | 500,000 | $56 | $605 | $65 | $702 |
| 60,001–80,000 | 500,000 | $65 | $702 | $74 | $799 |
| 80,001–100,000 | 500,000 | $73 | $788 | $82 | $885 |

## Standard

Base price: $18 per month, or $194 per year. Logo removal is included. One landing page is included; more are an add-on.

| Monthly emails | Contact limit | Email-credit charge, monthly | Email-credit charge, yearly total | Plan total, monthly | Plan total, yearly |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1–5,000 | 500 | $0 | $0 | $18 | $194 |
| 5,001–10,000 | 1,500 | $17 | $184 | $35 | $378 |
| 10,001–15,000 | 2,500 | $31 | $335 | $49 | $529 |
| 15,001–20,000 | 500,000 | $51 | $551 | $69 | $745 |
| 20,001–30,000 | 500,000 | $61 | $659 | $79 | $853 |
| 30,001–40,000 | 500,000 | $71 | $767 | $89 | $961 |
| 40,001–50,000 | 500,000 | $79 | $853 | $97 | $1,047 |
| 50,001–60,000 | 500,000 | $86 | $929 | $104 | $1,123 |
| 60,001–80,000 | 500,000 | $101 | $1,091 | $119 | $1,285 |
| 80,001–100,000 | 500,000 | $121 | $1,307 | $139 | $1,501 |
| 100,001–150,000 | 500,000 | $161 | $1,739 | $179 | $1,933 |
| 150,001–250,000 | 500,000 | $231 | $2,495 | $249 | $2,689 |
| 250,001–350,000 | 500,000 | $291 | $3,143 | $309 | $3,337 |
| 350,001–500,000 | 500,000 | $411 | $4,439 | $429 | $4,633 |

## Professional

Base price: $350 per month, or $3,780 per year, **before** email credits. The first row's plan total is the $499 / $5,389 entry price on the public pricing page. Ten marketing seats are included. Contact limit is 2,000,000 on every published tier.

| Monthly emails | Contact limit | Email-credit charge, monthly | Email-credit charge, yearly total | Plan total, monthly | Plan total, yearly |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1–150,000 | 2,000,000 | $149 | $1,609 | $499 | $5,389 |
| 150,001–250,000 | 2,000,000 | $249 | $2,689 | $599 | $6,469 |
| 250,001–500,000 | 2,000,000 | $349 | $3,769 | $699 | $7,549 |
| 500,001–1,000,000 | 2,000,000 | $649 | $7,009 | $999 | $10,789 |
| 1,000,001–2,000,000 | 2,000,000 | $1,129 | $12,193 | $1,479 | $15,973 |
| 2,000,001–3,000,000 | 2,000,000 | $1,513 | $16,340 | $1,863 | $20,120 |
| 3,000,001–4,000,000 | 2,000,000 | $1,820 | $19,656 | $2,170 | $23,436 |
| 4,000,001–5,000,000 | 2,000,000 | $2,097 | $22,648 | $2,447 | $26,428 |
| 5,000,001–6,000,000 | 2,000,000 | $2,516 | $27,173 | $2,866 | $30,953 |
| 6,000,001–7,000,000 | 2,000,000 | $2,935 | $31,698 | $3,285 | $35,478 |
| 7,000,001–8,000,000 | 2,000,000 | $3,355 | $36,234 | $3,705 | $40,014 |
| 8,000,001–10,000,000 | 2,000,000 | $4,193 | $45,284 | $4,543 | $49,064 |

## Enterprise

The public catalog lists Enterprise as custom. The API contains a placeholder amount. It is not a published plan price, so it is not listed here.

## Left out on purpose

- Non-USD currencies. The API publishes many. This file is USD only.
- SMS credits, WhatsApp, push, sales seats, and the other add-ons named above.
- Pay-as-you-go email credits. Brevo's pricing page says they exist and do not expire. The recurring-plan tables above are the subscription prices.
