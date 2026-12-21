# vicinbloom.nl — notes for Claude

Vic's flower business website, hosted for free on Azure Static Web Apps (Free plan).

## Cost rule (from Vic)
Before making ANY change to this website or its hosting, check whether it could lead to a cost or charge,
and if so, warn Vic clearly **before** doing it and wait for her OK. The site must stay at €0.

Things that cost money (avoid unless Vic explicitly agrees after a warning):
- Switching the Static Web App from **Free** to **Standard**, adding Front Door / enterprise edge, custom auth, private endpoints
- Creating any other Azure resource (database, storage, Functions outside the managed free ones, VMs, etc.)
- Choosing a paid Azure support plan
- Paid plans of Formspree (free: 50 submissions/month) or Behold (free: 1,200 views/month, 6 posts, daily update)
- Anything that needs a paid Wix plan (the domain vicinbloom.nl is registered and renewed at Wix)

Free and safe: editing index.html / images / testimonials.json, GitHub Actions on this public repo,
the daily Instagram refresh, Formspree and Behold on their free plans.

## Setup
- Azure subscription is pay-as-you-go (upgraded 21 Dec 2026) with a €1/month budget alert ("vicinbloom-alert") emailing Vic.
- Deploys: pushing to `main` deploys via `.github/workflows/azure-static-web-apps-*.yml` (also daily at 05:17 UTC to refresh Instagram posts from Behold).
- Forms → Formspree form `xaeozbby`. Testimonials: approved via a prefilled GitHub issue ("Approve testimonial: …"), handled by `approve-testimonial.yml`, stored in `testimonials.json`.
- Domain: Wix DNS — A record vicinbloom.nl → 172.168.218.80, CNAME www → blue-glacier-0c573ad10.6.azurestaticapps.net.
