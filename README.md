# Charity Agent Kit

Open source agent routines for small charities that run on volunteers.

Most small charities have no one whose job is admin. Gift Aid claims slip, grant deadlines are missed, donors wait weeks for a thank you, and trustees get their papers the night before. This kit packages the routines that run the back office of [Mehiel Foundation](https://mehiel.org), a UK registered charity (no. 1198017) with programmes in Pakistan, Uganda, Sierra Leone and Ghana, so any volunteer-run charity can set them up in an afternoon.

The routines were built and run in production on [Grok](https://grok.com) agents. They are plain-language instructions, so they also work in any agent that can read email, a calendar and a spreadsheet on a schedule.

## What is in the kit

| Routine | Runs | What it does |
|---|---|---|
| [Weekly briefing](routines/weekly-briefing.md) | Monday 08:00 | One page: money in, deadlines this fortnight, what is waiting on you |
| [Donor thanks](routines/donor-thanks.md) | Daily | Finds new gifts and drafts a personal thank you within a day |
| [Gift Aid and deadlines](routines/gift-aid-and-deadlines.md) | Weekly | Tracks Gift Aid claims, filing dates and grant reports before they are due |
| [Grant screening](routines/grant-screening.md) | On demand | Checks a funding call against your eligibility and says apply or skip, with reasons |
| [Ad Grant health check](routines/ad-grant-health-check.md) | Weekly | Checks a Google Ad Grant account for the problems that quietly stop ads serving |
| [Trustee pack](routines/trustee-pack.md) | Before each board meeting | Drafts the finance summary, programme update and decisions needed |

## How it works

1. Fill in [`charity-profile.md`](templates/charity-profile.md): who you are, your programmes, your funders, your rules. Every routine reads it first.
2. Create one agent per area (for example, one for the charity back office). Give it the profile and the routines you want.
3. Connect only what each routine needs: usually the charity mailbox, calendar and a donations spreadsheet.
4. Read [`principles.md`](principles.md). The most important rule: **agents draft, people send.** Nothing leaves the charity without a human approving it.

## Results at Mehiel Foundation

- Donor thank yous drafted the same day as the gift.
- Grant calls screened in minutes, with ineligible ones dropped before anyone writes a word.
- A stalled Google Ad Grant diagnosed (a bid cap losing over 90% of auctions on rank, no valid conversions) and fixed through the API after trustee approval.
- 486 Christmas sacks for families in Oxfordshire and Buckinghamshire coordinated across schools, volunteers and suppliers.

## Roadmap

- [ ] Setup guide for Grok agents, step by step, for non-technical trustees
- [ ] Volunteer rota routine
- [ ] Impact report drafting from programme data
- [ ] Simple installer that writes the profile from a short questionnaire

Contributions from charities using the kit are welcome. Open an issue with what worked and what did not.

## Licence

MIT. Free to use, change and share.
