# Client Website Audit Checklist

Use this checklist when taking over an existing website, preparing a maintenance proposal, or reviewing a site each quarter. Record the affected URL and evidence for every issue. Check only sites you own or are authorized to audit.

- **Website:**
- **Client:**
- **Audit date:**
- **Pages sampled:**

## 1. Uptime & SSL (7)

- [ ] **1.** Check that the homepage and key pages respond successfully with no server errors.
- [ ] **2.** Review uptime history for the past 30 days and record outages, duration, and known causes.
- [ ] **3.** Confirm uptime monitoring is active and alerts reach someone responsible for the site.
- [ ] **4.** Verify the SSL/TLS certificate matches every active hostname and has a valid certificate chain.
- [ ] **5.** Record the certificate expiration date and confirm automatic renewal is working.
- [ ] **6.** Check that HTTP requests redirect to HTTPS and no page loads insecure mixed content.
- [ ] **7.** Record domain expiration, auto-renewal status, and registrar contact details.

## 2. Security Headers (7)

- [ ] **8.** Check for **Content-Security-Policy** and note whether it is enforced or report-only; flag overly broad script permissions.
- [ ] **9.** Check for **Strict-Transport-Security** and review its max-age before recommending longer periods or subdomain coverage.
- [ ] **10.** Check for **X-Content-Type-Options: nosniff**.
- [ ] **11.** Check frame protection through the CSP `frame-ancestors` directive or **X-Frame-Options**.
- [ ] **12.** Check that **Referrer-Policy** limits the information sent to other websites.
- [ ] **13.** Check **Permissions-Policy** restricts browser features the site does not need, such as camera and microphone access.
- [ ] **14.** Review session cookies for Secure, HttpOnly, and SameSite attributes, and note unnecessary software version details in response headers.

## 3. Speed & Performance (7)

- [ ] **15.** Measure Largest Contentful Paint (LCP); aim for 2.5 seconds or less.
- [ ] **16.** Review Interaction to Next Paint (INP) from field data if available; aim for 200 milliseconds or less. Use Total Blocking Time as a lab signal otherwise.
- [ ] **17.** Review Cumulative Layout Shift (CLS); aim for 0.1 or less.
- [ ] **18.** Check server response time and look for slow origin responses or missing page caching.
- [ ] **19.** Identify oversized images, missing dimensions, and images that could use WebP or AVIF.
- [ ] **20.** Check text compression and browser cache headers for static assets.
- [ ] **21.** List unused third-party scripts, render-blocking resources, and fonts that delay rendering.

## 4. Broken Links & SEO (7)

- [ ] **22.** Crawl internal links and fix 404 pages, server errors, and links to missing files or images.
- [ ] **23.** Check important external links and downloadable documents.
- [ ] **24.** Review redirect chains and loops, and confirm old URLs redirect to the most relevant current pages.
- [ ] **25.** Check that important pages have unique titles, useful meta descriptions, and a clear main heading.
- [ ] **26.** Verify canonical URLs, XML sitemap coverage, and `robots.txt`.
- [ ] **27.** Look for accidental `noindex` tags and review indexing issues in Google Search Console.
- [ ] **28.** Review mobile usability, image alt text, and the accuracy of business contact information.

## 5. Forms & Conversions (7)

- [ ] **29.** Submit a test entry through each contact, signup, booking, and checkout form.
- [ ] **30.** Confirm notifications and confirmations are delivered and that integrations store the test entry.
- [ ] **31.** Check form validation, accessibility, and error messages on mobile and desktop.
- [ ] **32.** Review recent spam and confirm spam controls are not blocking genuine inquiries.
- [ ] **33.** Check that each main page has a clear, working call to action, including phone and booking links.
- [ ] **34.** Confirm conversion tracking records successful actions without sending personal data to analytics.
- [ ] **35.** Review privacy notices, cookie consent, and the retention of collected form data.

## 6. Backups (6)

- [ ] **36.** Confirm backups include both website files and the database.
- [ ] **37.** Check that recent scheduled backups completed successfully and that failures trigger alerts.
- [ ] **38.** Verify at least one backup is stored separately from the production server with restricted access.
- [ ] **39.** Compare backup frequency and retention with how often the site changes and how much data the client can afford to lose.
- [ ] **40.** Restore a recent backup to a test environment and verify the restored site works.
- [ ] **41.** Confirm a backup is taken before major updates and record who is responsible for recovery.

## Findings and priorities

| Priority | When to act | Examples |
| --- | --- | --- |
| High | Fix immediately | Site down, expired certificate, exposed admin area, no restorable backup, broken contact form |
| Medium | Schedule in the next maintenance cycle | Missing security headers, slow key pages, broken high-traffic links |
| Low | Plan for a later improvement | Minor metadata issues, small image optimizations |

| Issue | Affected URL / evidence | Priority | Recommended fix | Status |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |

Start with the free [Website Health Check](https://carepulse.moyoti.win/tools/website-health-check) and [HTTP Security Headers Checker](https://carepulse.moyoti.win/tools/security-headers-checker), then complete the checks that require access to the client's hosting or CMS.

[Back to README](../README.md)
