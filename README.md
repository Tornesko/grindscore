# GrindScore website

The site of GrindScore, a habit tracker and to-do list for iPhone: home, privacy policy, support and terms of use.

Plain HTML and one stylesheet. No build step, scripts, cookies or outside resources. Every link inside the site is
relative, so it works both under `/grindscore/` and at the root of a custom domain.

- Look at it locally: `python3 -m http.server`, then open http://localhost:8000.
- Publish: push to `main`. In Settings › Pages the source is the branch `main`, folder `/ (root)`.
- Custom domain: enter it in Settings › Pages and add the DNS records GitHub shows. The pages need no changes.

© GrindScore. All rights reserved.
