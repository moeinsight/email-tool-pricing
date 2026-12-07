# Klaviyo

Retrieved 2026-12-07 (Asia/Shanghai) from the plan data embedded in [klaviyo.com/pricing](https://www.klaviyo.com/pricing). The visible page is a slider. These figures are the `steps` and `prices` arrays that slider uses for the Email and Marketing plans, not estimates between stops.

The same page states the two prices the slider opens on: Email is $20/month at 500 active profiles, and Marketing is $25/month at 500 active profiles. Those match the first row below.

## How the price works

Klaviyo bills **active profiles**: contacts you can still email. Suppressed and unsubscribed profiles are not in that count. A phone number alone does not put a profile on the email plan.

Every published step includes **10 times as many marketing emails per month as active profiles**. At 500 profiles that is 5,000 emails. At 10,000 profiles that is 100,000 emails. There is no separate send-price table.

**Self-serve plans bill monthly.** Klaviyo's pricing FAQ says annual billing is not offered for self-serve customers paying by credit card. Annual billing is only on Custom plans through sales. There is no annual-equivalent column in this file.

Over 150,000 active profiles, or for several brands, the page offers a Custom plan with no public price.

If you pass your active-profile limit, Klaviyo does not stop sending. You are notified and moved to a higher tier on the next billing cycle. On the Free plan, passing the limit blocks sending until you are back under 250 active profiles.

A limited-time offer on the pricing page prices the **first month** of an eligible Marketing plan at $1, for up to 5,000 active profiles. That is a promotion, not the monthly list price. The Marketing column below is the ongoing monthly amount in the page data.

SMS, MMS, RCS, and WhatsApp are billed per message on top of these plans. The page's US toll-free SMS example starts at $0.011 per message. Those rates are not tabulated here.

## Free plan

| | |
| --- | --- |
| Price | $0 |
| Active profiles | Up to 250 |
| Emails | 500 per month |
| Also included, as stated on the page | $10 of Composer usage, $5 of mobile messages, Social marketing and Customer Hub for 250 profiles, Reviews for 50 orders, Customer Agent for 10 resolutions, Helpdesk for 10 tickets |

## Email and Marketing plans, USD per month

| Active profiles | Emails / month | Email plan, monthly | Marketing plan, monthly |
| ---: | ---: | ---: | ---: |
| 500 | 5,000 | $20 | $25 |
| 1,000 | 10,000 | $30 | $40 |
| 1,500 | 15,000 | $45 | $60.85 |
| 2,500 | 25,000 | $60 | $80 |
| 3,000 | 30,000 | $70 | $90 |
| 3,500 | 35,000 | $80 | $105 |
| 5,000 | 50,000 | $100 | $130 |
| 5,500 | 55,000 | $110 | $145 |
| 6,000 | 60,000 | $130 | $170 |
| 6,500 | 65,000 | $140 | $185 |
| 10,000 | 100,000 | $150 | $195 |
| 10,500 | 105,000 | $175 | $225.85 |
| 11,000 | 110,000 | $200 | $250 |
| 11,500 | 115,000 | $225 | $280.85 |
| 12,000 | 120,000 | $250 | $310 |
| 12,500 | 125,000 | $275 | $340.85 |
| 13,000 | 130,000 | $300 | $370 |
| 13,500 | 135,000 | $325 | $400.85 |
| 15,000 | 150,000 | $350 | $430 |
| 20,000 | 200,000 | $375 | $470.85 |
| 25,000 | 250,000 | $400 | $505 |
| 26,000 | 260,000 | $425 | $535.85 |
| 27,000 | 270,000 | $450 | $565 |
| 28,000 | 280,000 | $475 | $595.85 |
| 30,000 | 300,000 | $500 | $625 |
| 35,000 | 350,000 | $550 | $685 |
| 40,000 | 400,000 | $600 | $740 |
| 45,000 | 450,000 | $650 | $805 |
| 50,000 | 500,000 | $720 | $885 |
| 55,000 | 550,000 | $790 | $965 |
| 60,000 | 600,000 | $860 | $1,045 |
| 65,000 | 650,000 | $930 | $1,125 |
| 70,000 | 700,000 | $1,000 | $1,200 |
| 75,000 | 750,000 | $1,070 | $1,275 |
| 80,000 | 800,000 | $1,140 | $1,355 |
| 85,000 | 850,000 | $1,205 | $1,425.85 |
| 90,000 | 900,000 | $1,265 | $1,485.85 |
| 95,000 | 950,000 | $1,325 | $1,550.85 |
| 100,000 | 1,000,000 | $1,380 | $1,610 |
| 105,000 | 1,050,000 | $1,440 | $1,670 |
| 110,000 | 1,100,000 | $1,495 | $1,730.85 |
| 115,000 | 1,150,000 | $1,555 | $1,790.85 |
| 120,000 | 1,200,000 | $1,610 | $1,850 |
| 125,000 | 1,250,000 | $1,670 | $1,910 |
| 130,000 | 1,300,000 | $1,725 | $1,965.85 |
| 135,000 | 1,350,000 | $1,785 | $2,030.85 |
| 140,000 | 1,400,000 | $1,840 | $2,085 |
| 145,000 | 1,450,000 | $1,900 | $2,145 |
| 150,000 | 1,500,000 | $1,955 | $2,200.85 |

150,000 is the last self-serve step on the page. Above that, pricing is custom.

## Left out on purpose

- Add-on prices for mobile messages, Customer Hub, social, reviews, Composer, Customer Agent, Helpdesk, and the data platform. The pricing page prices those on their own sliders.
- The $1 first-month Marketing promotion.
- Any annual price. None is published for self-serve plans.
