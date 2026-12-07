# Email tool pricing

Open, dated list prices for email marketing tools.

**[Email TCO calculator](https://martechpricing.com/tools/email-tco-calculator/)** — price a real sending pattern, not just the sticker on a pricing page.

[MarTechPricing.com](https://martechpricing.com) is a free SaaS pricing calculator and total-cost comparison platform. These tables are a public record of the list prices behind that kind of comparison.

Prices were copied from each vendor's official pricing page or official pricing catalog on **2026-12-07** (Asia/Shanghai). Taxes, coupons, and add-ons are excluded unless a table says otherwise. A full source list is in [SOURCES.md](SOURCES.md).

## How to read the tables

Three differences change the number you pay.

**Contact-based plans** charge for the size of the list: subscribers, contacts, or active profiles. You pay the published bucket that covers your count. A list of 800 people on an "up to 1,000" bucket pays the 1,000 price. This repo does not fill gaps between buckets a vendor did not publish.

**Send-capped plans** either charge for email volume (Brevo) or cap sends as a multiple of the tier. MailerLite Comfort and Klaviyo use 10× the tier. Omnisend Standard uses 12× the bucket ceiling. Mailchimp Essentials uses 10×, Standard 12×, and Premium 15×. Passing the cap can pause sending, ask you to upgrade, or bill an overage. The vendor file says which.

**Monthly and annual billing** are different prices. "Monthly" means the price when you pay each month. "Annual, per month" is the figure the vendor prints for annual billing. Some discounts are narrower than that:

- Sender's 30% annual discount applies to the **first year**. Renewal is 12 × the monthly price.
- Omnisend's discount is **three months paid upfront** (30% off). The page does not publish an annual rate.
- Klaviyo's pricing FAQ says self-serve plans have **no annual billing**.
- Mailchimp prints a Premium price for the **first 12 months**, then a higher monthly price. A full annual rate card was not public.

**Free-plan walls.** A $0 plan stops at a list cap, a send cap, or both. Passing a hard cap usually pauses sending until you upgrade or delete contacts. Brevo Free and Mailchimp Free also have a **daily** send cap, separate from the monthly one.

## Free plans

| Vendor | List cap | Send cap |
| --- | --- | --- |
| [MailerLite](pricing/mailerlite.md) | 250 active subscribers | 2,500 emails / month |
| [Klaviyo](pricing/klaviyo.md) | 250 active profiles | 500 emails / month |
| [Brevo](pricing/brevo.md) | 100,000 contacts stored | 300 emails / day |
| [Omnisend](pricing/omnisend.md) | 250 contacts | 500 emails / month |
| [Mailchimp](pricing/mailchimp.md) | 250 contacts | 500 emails / month, and 250 / day |
| [beehiiv](pricing/beehiiv.md) | 2,500 subscribers | Unlimited |
| [Sender](pricing/sender.md) | 2,500 subscribers | 15,000 emails / month |
| [Kit](pricing/kit.md) | 10,000 subscribers | No sending limit |
| [Constant Contact](pricing/constant-contact.md) | No free plan (trial only) | — |

## Monthly list price, USD

The cell is the monthly price of that plan at the published bucket that covers the column. A dash means the vendor did not publish a price for that size in the sources we retrieved. Brevo is omitted here because it prices **email volume**, not list size. See [pricing/brevo.md](pricing/brevo.md).

| Plan | 500 | 1,000 | 2,500 | 5,000 | 10,000 | 15,000 | 25,000 | 50,000 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [MailerLite Comfort](pricing/mailerlite.md) | $12 | $19 | $33 | $49 | $89 | $129 | $179 | $319 |
| [MailerLite Power](pricing/mailerlite.md) | $25 | $39 | $49 | $69 | $129 | $179 | $239 | $389 |
| [Klaviyo Email](pricing/klaviyo.md) | $20 | $30 | $60 | $100 | $150 | $350 | $400 | $720 |
| [Klaviyo Marketing](pricing/klaviyo.md) | $25 | $40 | $80 | $130 | $195 | $430 | $505 | $885 |
| [Omnisend Standard](pricing/omnisend.md) | $16 | $20 | $44 | $81 | $132 | $207 | $282 | $413 |
| [Omnisend Pro](pricing/omnisend.md) | $59 | $59 | $59 | $90 | $150 | $348 | $400 | $715 |
| [Mailchimp Essentials](pricing/mailchimp.md) | $13 | — | — | — | — | — | — | $385 |
| [Mailchimp Standard](pricing/mailchimp.md) | $20 | — | — | — | — | — | — | — |
| [Mailchimp Premium](pricing/mailchimp.md) | — | — | — | — | $350 | — | — | — |
| [beehiiv Lite](pricing/beehiiv.md) | — | $59 | $79 | $109 | $139 | — | $199 | $299 |
| [beehiiv Pro](pricing/beehiiv.md) | — | $109 | $149 | $199 | $239 | — | $349 | $469 |
| [Sender Standard](pricing/sender.md) | $9 | $15 | $27 | $39 | $69 | $109 | $149 | $259 |
| [Sender Professional](pricing/sender.md) | $15 | $20 | $44 | $79 | $127 | $200 | $280 | $460 |
| [Kit Creator](pricing/kit.md) | — | $39 | — | — | — | — | — | — |

Notes on dashes and special cells:

- **beehiiv** has no 500-subscriber row. Lists from 1 to 1,000 subscribers pay the "Up to 1,000" price in the 1,000 column. There is no 15,000 bucket. The next row after 10,000 is 25,000.
- **Omnisend Pro** is $59 for every published bucket through 2,500 contacts, which is why 500, 1,000, and 2,500 match. The page shows that plan as up to 2,500 contacts until you pick a larger bucket. The Omnisend cells are the monthly list price with the 3-month prepay toggle off. With the toggle on, those prices are 30% lower. See the vendor file.
- **Mailchimp** cells are the only contact tiers with a printed dollar amount. Premium at 10,000 contacts is the price **after** the first 12 months. The first 12 months are $297.50/month. Standard's published top tier is $800/month at up to 100,000 contacts, which is above this table. Essentials at 50,000 contacts is the "$385/mo tier" on the compare page.
- **Kit** states a 1,000-subscriber Creator tier at $39/month and a 3,000-subscriber Creator tier at $59/month. The 3,000 tier is not the same as 2,500, so the 2,500 column stays empty. Other slider stops were not in the page source.
- **Klaviyo Marketing** at 1,500 profiles is $60.85 in the page data. The round numbers in this summary are the exact published amounts at these stops. A first-month $1 Marketing promotion, for up to 5,000 profiles, is a promotion. It is not the monthly price in the table.

## Annual or prepaid monthly equivalent, USD

Where the vendor prints an annual per-month figure, it is below. Sender's column is the **first year** only.

| Plan | 500 | 1,000 | 2,500 | 5,000 | 10,000 | 15,000 | 25,000 | 50,000 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [MailerLite Comfort](pricing/mailerlite.md) | $10.80 | $17.10 | $29.70 | $44.10 | $80.10 | $116.10 | $161.10 | $287.10 |
| [MailerLite Power](pricing/mailerlite.md) | $22.50 | $35.10 | $44.10 | $62.10 | $116.10 | $161.10 | $215.10 | $350.10 |
| [beehiiv Lite](pricing/beehiiv.md) | — | $49 | $69 | $95 | $119 | — | $169 | $249 |
| [beehiiv Pro](pricing/beehiiv.md) | — | $95 | $129 | $169 | $199 | — | $299 | $399 |
| [Sender Standard, first year](pricing/sender.md) | $6.30 | $10.50 | $18.90 | $27.30 | $48.30 | $76.30 | $104.30 | $181.30 |
| [Sender Professional, first year](pricing/sender.md) | $10.50 | $14 | $30.80 | $55.30 | $88.90 | $140 | $196 | $322 |

Klaviyo has no self-serve annual price. Omnisend's prepay prices are in [pricing/omnisend.md](pricing/omnisend.md). Brevo publishes a **yearly total** for each email-volume tier in [pricing/brevo.md](pricing/brevo.md). Constant Contact's 12-month prepay, on the **starting** price only, is Lite $10.20, Standard $29.75, and Premium $68 per month. Kit's billing article gives one annual total: $590 for a year of the $59 Creator plan.

## Brevo, by monthly email volume

Brevo's paid plans are a base price plus a stairstep email-credit charge. The totals below are that sum, which is how Brevo defines the Professional entry price of $499. Contact limits ride along with the volume tier and are in the vendor file.

| Monthly emails | Starter total / month | Standard total / month | Professional total / month |
| --- | ---: | ---: | ---: |
| 1–5,000 | $9 | $18 | — |
| 5,001–10,000 | $17 | $35 | — |
| 10,001–15,000 | $25 | $49 | — |
| 1–150,000 | — | — | $499 |

Professional starts at 150,000 emails. The full credit ladder, yearly totals, and contact caps are in [pricing/brevo.md](pricing/brevo.md).

## Vendor tables

- [MailerLite](pricing/mailerlite.md) — full USD subscriber ladder for Comfort and Power
- [Klaviyo](pricing/klaviyo.md) — every self-serve Email and Marketing profile step
- [Brevo](pricing/brevo.md) — email-volume tiers, with contact limits
- [Omnisend](pricing/omnisend.md) — every slider stop for Standard and Pro
- [Mailchimp](pricing/mailchimp.md) — the contact tiers with a printed price
- [beehiiv](pricing/beehiiv.md) — published Lite and Pro buckets
- [Sender](pricing/sender.md) — Standard and Professional through 200,000 subscribers
- [Kit](pricing/kit.md) — Free cap, plus the Creator tiers with a printed price
- [Constant Contact](pricing/constant-contact.md) — starting prices only

## Not included

**Moosend.** [moosend.com/pricing](https://moosend.com/pricing/) was retrieved the same day. The page did not include a subscriber price table, so no Moosend prices are listed.

**Constant Contact contact tiers.** Starting prices are included. The page did not say which list size those starting prices cover.

**Slider stops without a printed price.** Kit, beyond the two Creator tiers in the billing article. Mailchimp, beyond the six prices in its file. beehiiv, anything between the published buckets. Sender, high-volume sizes other than the catalog's 225,000-subscriber example.

## License

[MIT](LICENSE).
