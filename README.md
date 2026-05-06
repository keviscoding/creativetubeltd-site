# CreativeTube Ltd — Corporate Site

Single-page static site for **creativetubeltd.com**. The legal entity
behind Muzo and Clippr.

## Deploy

This is plain HTML/CSS — no build step. Drop it into any static host:

- **Cloudflare Pages**: free, recommended. Connect this repo, no build
  command, output dir `/`.
- **DigitalOcean App Platform**: add a Static Site service pointing at
  this repo, no build command.
- **Vercel / Netlify**: same flow.

## Domain

Custom domain: `creativetubeltd.com` (registered at Namecheap). Add the
hosting provider's CNAME or nameservers per their docs — Apple wants
the WHOIS to publicly resolve to a real, working website.

## Why this exists

Apple Developer Program enrollment for organizations requires a public
company website at a domain associated with the legal entity. This is
that site. Keep it minimal but real:

- Clear company name + activities
- Real contact methods
- Lists products
- Links to product privacy / terms
