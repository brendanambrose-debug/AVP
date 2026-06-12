# Ambrose Video — New Website

Static site for Ambrose Video Publishing. No build step, no dependencies — plain HTML/CSS/JS.

## Pages
- `index.html` — Homepage (filmstrip hero, newest titles, institutional band)
- `screening-room.html` — Full catalog: 67 titles, search + category filters, quote-request form

## Deploying (Cloudflare Pages)
1. Push this folder to a GitHub repo
2. Cloudflare dashboard → Workers & Pages → Create → Pages → connect the repo
3. Build settings: framework = None, build command = (leave empty), output dir = `/`
4. Deploy. Site goes live at `<project>.pages.dev`
5. Custom domain: add `new.ambrosevideo.com` (test) or `ambrosevideo.com` (cutover) in the Pages project's Custom Domains tab

## Making changes
- Catalog titles live in the `const T = [...]` array in `screening-room.html` — edit text there, the page renders from it
- Buy buttons: replace each toast placeholder with a Stripe Payment Link URL when ready
- Quote form: currently a demo — wire to a form service (e.g. a static-form endpoint) or a simple mailto

## To do
- [ ] Confirm correct contact info (site says 913 number / customerservice@; PDF catalog says Elnor Barron / 866 number)
- [ ] Stripe Payment Links for public purchases
- [ ] Form backend for quote requests
- [ ] About / Policies / Pricing pages
- [ ] Decide fate of Institutional Access streaming (keep legacy system on subdomain)
