# Sources

Every price and limit in this repository was taken from the vendor's own pricing page, pricing catalog, or help center. Pages were retrieved on **2026-12-07** (Asia/Shanghai). Where a vendor stamps its own catalog with an earlier date, that date is listed too.

No affiliate links, deal sites, or review roundups were used as the source of a number.

## MailerLite

- https://www.mailerlite.com/pricing.md — official pricing catalog. The file says it was last updated September 8, 2026.
- https://www.mailerlite.com/pricing — HTML pricing page.

Used for `pricing/mailerlite.md`. USD table only. EUR is on the same catalog and was not copied.

## Klaviyo

- https://www.klaviyo.com/pricing

The page is a slider. Tier prices are the Email and Marketing `prices` arrays, aligned with the `steps` array (active profiles and monthly sends), in the pricing page retrieved that day. The opening prices ($20 Email and $25 Marketing at 500 profiles) and the "no annual billing for self-serve" statement are also printed in the page FAQ.

Used for `pricing/klaviyo.md`.

## Brevo

- https://www.brevo.com/pricing.md — official catalog. The file says it was generated on 2026-09-29.
- https://pricing-backend.brevo.com/public/pricing/api/plans/all — public pricing API linked from that catalog. USD tiers in the API matched the catalog on the retrieval date.
- https://www.brevo.com/pricing/ — human pricing page. Confirms Starter is priced from the base rate, Standard at $18/month or $194/year, and Professional at $499/month or $5,389/year.
- https://help.brevo.com/hc/en-us/articles/208580669-About-Brevo-pricing-plans — Free plan limits.

Used for `pricing/brevo.md`.

## Omnisend

- https://www.omnisend.com/pricing/

Contact buckets are the slider labels on the page. Monthly list prices and email allowances are the Standard and Pro tables in the pricing page source. The 30% prepay column is the discount the page applies when "Pay 3 months upfront (save 30%)" is on. The default view uses that discount.

Used for `pricing/omnisend.md`.

## Mailchimp

- https://mailchimp.com/pricing/marketing/
- https://mailchimp.com/pricing/marketing/compare-plans/ — send multiples, the $385 Essentials tier at 50,000 contacts, and the $800 Standard tier at 100,000 contacts.
- https://mailchimp.com/help/about-mailchimp-pricing-plans/ — what counts as a contact, plan maximums, and send multiples.
- https://mailchimp.com/landers/pricing/essentials/ — $13/month for up to 500 contacts.
- https://mailchimp.com/landers/pricing/standard/ — $20/month for up to 500 contacts.
- https://mailchimp.com/landers/pricing/premium/ — $297.50/month for the first 12 months, then $350/month, for up to 10,000 contacts.

Used for `pricing/mailchimp.md`. Intermediate calculator tiers were not printed and were not estimated.

## beehiiv

- https://www.beehiiv.com/pricing.md — official catalog, generated from the same plan data as the website. It says not to interpolate and not to scrape the HTML slider.
- https://www.beehiiv.com/pricing — canonical pricing page.

Used for `pricing/beehiiv.md`.

## Sender

- https://www.sender.net/pricing.md — official catalog. The file says it was last updated 2026-11-05.
- https://www.sender.net/pricing/ — live pricing page. The catalog says the slider wins if the two differ.

Used for `pricing/sender.md`. High-volume sizes other than the catalog's 225,000-subscriber example were not copied.

## Kit

- https://kit.com/pricing — Free plan cap (10,000 subscribers), no sending limits, and the annual toggle label.
- https://help.kit.com/en/articles/2502679-billing-at-kit — Creator tier examples at 1,000 subscribers ($39/month) and 3,000 subscribers ($59/month), and the annual rule of 12 months for the price of 10, with a $590 annual example for the $59 plan.

Used for `pricing/kit.md`. The pricing slider's other stops were not in the retrieved page source.

## Constant Contact

- https://www.constantcontact.com/pricing — starting prices, 12-month prepay equivalents, the 3-month introductory prices, send multiples, and the $0.002 overage.

Used for `pricing/constant-contact.md`. The contact count attached to each starting price was not on the retrieved page.

## Checked and left out

- https://moosend.com/pricing/ — retrieved the same day. The HTML did not include a subscriber price table, so Moosend is not in the comparison.
