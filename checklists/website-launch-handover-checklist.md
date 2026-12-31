# Website Launch and Client Handover Checklist

Copy this checklist for each project and check items off as you go. Mark anything that does not apply as N/A with a short note.

- **Website:**
- **Client:**
- **Planned launch date:**
- **Responsible developer:**

## 1. Pre-Launch QA (10)

- [ ] **1.** **Production build:** Run a clean production build and fix all build errors and failed tests.
- [ ] **2.** **Final content:** Remove placeholder text, dummy products, and draft pages; have the client proofread prices, addresses, phone numbers, and opening hours.
- [ ] **3.** **Responsive layout:** Check key pages on a phone, a tablet, and a desktop, including navigation menus and tables.
- [ ] **4.** **Cross-browser testing:** Test the main user journeys in current Chrome, Firefox, Safari, and Edge.
- [ ] **5.** **Accessibility:** Navigate by keyboard, check visible focus states, confirm image alt text and form labels, and review color contrast.
- [ ] **6.** **Links and media:** Crawl for broken internal links and missing images, and manually check important external links.
- [ ] **7.** **Performance:** Compress images, enable lazy loading below the fold, and run Lighthouse on the homepage and a key landing page.
- [ ] **8.** **Search metadata:** Set unique page titles, meta descriptions, canonical URLs, and social sharing metadata.
- [ ] **9.** **Indexing:** Remove production `noindex` directives and staging blocks, publish an XML sitemap, and review `robots.txt`.
- [ ] **10.** **Error pages and tracking:** Confirm unknown URLs return a real 404 page, switch analytics to the production property, and verify consent behavior where required.

## 2. DNS Cutover (9)

- [ ] **11.** **Current configuration:** Export or record all existing DNS records before making any changes.
- [ ] **12.** **TTL reduction:** Lower the TTL of records that will change to about 300 seconds, at least one previous TTL period before launch.
- [ ] **13.** **New hosting readiness:** Add the custom domain to the new host and verify the site on the new host before changing public DNS.
- [ ] **14.** **Email records:** Preserve MX, SPF, DKIM, and DMARC records, especially if you are changing nameservers.
- [ ] **15.** **Domain validation:** Check any CAA records allow the chosen certificate authority to issue certificates.
- [ ] **16.** **Rollback plan:** Record the previous website records and agree on who can restore them; keep the old hosting available during the transition.
- [ ] **17.** **Cutover:** Update only the planned A, AAAA, CNAME, or alias records, and remove stale records that still point visitors to the old site.
- [ ] **18.** **Canonical domain and HTTPS:** Verify the TLS certificate, redirect HTTP to HTTPS, and redirect the alternate apex or `www` hostname to the preferred domain.
- [ ] **19.** **Live verification:** Query several public DNS resolvers, check legacy URL redirects, and restore normal TTL values after the launch is stable.

## 3. Forms & Email (8)

- [ ] **20.** **End-to-end delivery:** Submit every form on the live site and confirm each notification reaches the correct client inbox rather than spam.
- [ ] **21.** **Validation and errors:** Test required fields and invalid input, and confirm visitors see a clear error if sending fails.
- [ ] **22.** **Spam protection:** Enable appropriate rate limiting or spam filtering and confirm legitimate visitors can still submit.
- [ ] **23.** **Email authentication:** Send through the production mail provider and inspect a received message for passing SPF, DKIM, and DMARC checks.
- [ ] **24.** **Confirmation messages:** Check autoresponders, sender names, reply-to addresses, and the content of confirmation pages.
- [ ] **25.** **CRM and integrations:** Verify submissions appear once in the CRM, spreadsheet, or webhook destination, without duplicates.
- [ ] **26.** **Privacy and retention:** Link to the privacy policy where personal data is collected, collect only necessary fields, and define how long submissions are kept.
- [ ] **27.** **Fallback contacts:** Test email, phone, booking, and chat links on mobile.

## 4. Security & Backups (9)

- [ ] **28.** **Updates:** Use supported versions of the CMS, runtime, themes, and dependencies, and apply available security patches.
- [ ] **29.** **Secrets:** Store production secrets in the hosting environment and confirm none are present in the repository or client-side code.
- [ ] **30.** **HTTPS and cookies:** Fix mixed-content warnings, enable automatic certificate renewal, and set Secure, HttpOnly, and SameSite cookie attributes where appropriate.
- [ ] **31.** **Security headers:** Configure Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, and frame protection; start with a short HSTS max-age and a report-only CSP if needed.
- [ ] **32.** **Accounts:** Enable multi-factor authentication for administrator accounts, remove unused users and default passwords, and apply least-privilege roles.
- [ ] **33.** **Private resources:** Confirm admin areas require authentication and that debug output, backup files, and directory listings are not publicly accessible.
- [ ] **34.** **Automated backups:** Schedule backups of site files and the database, store a copy separately from the production server, and set a retention period.
- [ ] **35.** **Restore test:** Restore a recent backup in a separate environment and record the recovery steps.
- [ ] **36.** **Launch snapshot:** Take a fresh backup of the old site before cutover and create an initial backup of the new production site.

## 5. Client Handover (8)

- [ ] **37.** **Ownership:** Confirm the domain, hosting, analytics, and search console accounts are owned by or accessible to the client, as agreed.
- [ ] **38.** **Secure access transfer:** Invite the client to each service or share credentials through a password manager, never in a plain-text email.
- [ ] **39.** **Source code and assets:** Deliver the agreed source code, original design assets, and documentation, and list third-party licenses and renewal dates.
- [ ] **40.** **Deployment and rollback notes:** Document how to deploy a change and how to roll back to the previous version.
- [ ] **41.** **Content training:** Show the client how to edit common pages, upload images, and review form submissions.
- [ ] **42.** **Monitoring and search:** Set up uptime alerts to the correct recipient, submit the sitemap in Google Search Console, and confirm analytics records live traffic.
- [ ] **43.** **Renewals:** Record domain and hosting expiration dates, who pays for them, and whether auto-renewal is enabled.
- [ ] **44.** **Maintenance agreement:** Define what ongoing support includes, response times, exclusions, and pricing, and present monthly care plan options if applicable.

## Launch sign-off

| Record | Details |
| --- | --- |
| Launch completed at | |
| Outstanding issues and owner | |
| Client handover date | |
| First follow-up check | |

Prefer to save your progress in the browser, copy the results, or print the checklist? Use the [free interactive website launch checklist](https://carepulse.moyoti.win/tools/website-launch-checklist).

[Back to README](../README.md)
