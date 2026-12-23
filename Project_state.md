Project State: RizHashim Personal Website

Last Updated: December 23, 2026
Live Temporary URL: github.io
Target Custom Domain: hal.se (Pending DNS verification)
Repository: RizHashim/rizhashim.github.io (Public)

1. Completed Milestones

• Isolated Repository Setup: Created a dedicated public repository named rizhashim.github.io so existing GitHub project repositories remain completely untouched.
• Live GitHub Pages Hosting: Deployed initial index.html and verified the base site is live at https://github.io.
• Responsive Dark Matte / AMOLED Theme: Designed a single-file responsive layout using pure black (#000000) for AMOLED battery savings, dark matte (#121212) cards for low-glare IPS/desktop readability, and CSS Grid (auto-fit) for automatic mobile-to-desktop scaling.
• FreeDNS CNAME Configuration: Pointed handy.hal.se via CNAME record to rizhashim.github.io on FreeDNS (afraid.org).
• Custom Domain Verification Initiated: Added handy.hal.se in GitHub Profile Settings > Pages and drafted an email request to dnsadmin@afraid.org to lift the underscore (_) TXT record restriction.

2. Current Blocker (handy.hal.se Matter)

• Issue: GitHub requires a TXT verification record (_github-pages-challenge-RizHashim.handy.hal.se with value "5d8bfab7e221bd089e5277562998cc") before allowing handy.hal.se to be saved in the repository's Custom Domain settings.
• Cause: FreeDNS (afraid.org) restricts regular users from creating records starting with _ on shared public domains (hal.se) by default.
• Current Status: Left handy.hal.se in "Pending/Unverified" state on GitHub Profile Settings while waiting for dnsadmin@afraid.org to reply. This red warning does not affect the live https://github.io site.

3. Next Steps (To-Do)


Immediate (Website Design & Content)

1. Update index.html: Replace the placeholder "Hello" text in RizHashim/rizhashim.github.io with the new AMOLED black & dark matte responsive template.
2. Showcase Real Projects: Either manually edit the project cards in index.html or add a small JavaScript fetch script to automatically list your public repositories from the GitHub API (https://github.com).
3. Customize Profile Details: Add your bio, contact links, and any custom CSS styling or separate style.css / script.js files as the site grows.

Pending FreeDNS Admin Reply (handy.hal.se)

1. Add Verification Record: Once dnsadmin@afraid.org grants _ record access (or adds it for you), ensure the TXT record _github-pages-challenge-RizHashim.handy.hal.se = "27522c82792db90b4dcb3d16159b06" is active in FreeDNS.
2. Verify on GitHub Profile: Go to GitHub Profile Settings > Pages, click ... next to handy.hal.se > Continue verifying, and click Verify until it turns green.
3. Bind to Repository: Open RizHashim/rizhashim.github.io > Settings > Pages, enter handy.hal.se under Custom domain, click Save, and enable Enforce HTTPS.
4. (Fallback Option) If FreeDNS declines _ record access, either continue using https://github.io directly or register a free developer subdomain (such as is-a.dev or ClouDNS) that supports _ TXT records.
