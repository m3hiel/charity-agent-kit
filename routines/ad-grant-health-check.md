# Google Ad Grant health check

**Schedule:** weekly, Monday 07:30
**Needs:** read access to the Google Ads account (API or connector), the charity website, `charity-profile.md`

Google Ad Grants gives eligible charities free search advertising, but accounts often stop serving without anyone noticing. This routine was built after an account at Mehiel Foundation went weeks with almost no impressions.

## Instructions

Check the last 7 and 28 days and report:

1. **Delivery.** Impressions, clicks, click-through rate per campaign. Flag any campaign with near zero impressions.
2. **Lost impressions.** Share of auctions lost to rank. A high share usually means a manual bid cap is too low; Ad Grants accounts can use Maximise Conversions without a cap.
3. **Conversions.** Are any conversions recorded? Is each conversion action a real outcome (a completed donation, a sign-up) and not a page load? Duplicate or page-load conversions mislead the bidding.
4. **Compliance.** Click-through rate against the programme's minimum, keywords with low quality, single-word keywords, and ad groups with only one ad.
5. **Landing pages.** Do the ads point to live pages on the charity website, and does the donation page work?

## Output

A short list: what is wrong, the likely cause, and the proposed fix. Then stop.

## Rules

- Read only. Propose changes; apply them only after the approver says yes to the specific list, then verify each change and report back.
- Do not create paid (non-grant) campaigns or change billing, ever.
