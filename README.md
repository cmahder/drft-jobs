# DRFT jobs board

Building products leadership job board for DRFT Advisory, served at jobs.drftadvisory.com by Netlify.

- `index.html`: the page. Reads listings from `data/jobs.json`; no build step.
- `data/jobs.json`: `vetted` (owner-confirmed roles; `status` is `pending` or `live`) and `jobs` (aggregated public postings, each linking to the original listing). The weekly n8n refresh rewrites this file only.
- Listing rules: leadership titles only (GM, Branch Manager, President, COO, VP/Director of Ops, Controller, and sales leaders: VP/Director of Sales, National/Regional Sales Manager, Sales Manager; not individual reps), lower middle market building products distributors and manufacturers; drop roles older than 45 days unless the source shows them still open. Don't scrape LinkedIn or Indeed.
- Forms (Netlify Forms): `vetted-role` (owners) and `candidate-bench` (candidates).

## Calendly links
- Employer onboarding (public, on the owner form): https://calendly.com/chris-drftadvisory/employer-onboarding
- Candidate onboarding (not on the page; send only after an application is reviewed and approved): https://calendly.com/chris-drftadvisory/candidate-onboarding
- First call, owner and candidate (not on the page; send only after an owner says yes, with the candidate ID in the intake question): https://calendly.com/chris-drftadvisory/drft-employer-candidate-intro
