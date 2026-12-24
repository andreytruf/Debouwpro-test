# Wix-to-DE BOUW PRO redirect plan

The [Wix page sitemap](https://www.debouwnl.com/pages-sitemap.xml) lists three URLs. Each currently serves HTTP 200 on the old host.

| Old URL | Proposed permanent destination |
| --- | --- |
| https://www.debouwnl.com/ | https://debouwpro.nl/ |
| https://www.debouwnl.com/diensten | https://debouwpro.nl/#diensten |
| https://www.debouwnl.com/projecten | https://debouwpro.nl/#inspiratie |

The services and projects sections live on the new homepage. The fragment takes visitors to the relevant section, while the homepage remains the canonical URL. The new `www` host already redirects to the apex and preserves the tested paths. On the apex, `/diensten` and `/projecten` return 404, so those paths cannot serve as redirect destinations.

After approval to change the old site, configure exact HTTP 301 redirects on the old host directly to the final HTTPS destinations, in one hop. Verify any old-host aliases and known inbound URLs from Search Console or access logs if available. Preserve query parameters and keep unmatched paths on their normal 404 handling. Confirm each redirect and destination, including the homepage anchors, before submitting the new sitemap. Keep `www.debouwpro.nl` canonicalization in place.
