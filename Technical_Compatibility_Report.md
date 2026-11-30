# Email Compatibility Report

**Project:** Suresh Kumar Business Advisory — The Advisory Edit / December 2026  
**Test date:** 30 November 2026  
**Browser:** Chromium 156.0.8078.73, headless, sandbox environment

## Files and tools used

`newsletter.html` is a 9,676-byte HTML file. The preview depends on five local PNGs in `optimized_images/` and six local review destinations in `LANDING_PAGE/`. Chromium was driven with Playwright. Browser evidence is in `EVIDENCE/`.

## Browser tests

At viewport widths 375px, 480px, and 600px, document width equaled viewport width (no horizontal overflow). The rendered email table measured 351px, 456px, and 576px respectively because the outer preview has 12px gutters. At a 1200px desktop viewport, the email measured 600px and was centered. All five images loaded at all tested widths. All 11 anchor instances resolved to local landing pages containing a page heading. Pressing Tab focused a linked image and Chromium exposed its default automatic focus outline. Full-page screenshots document these observations.

The HTML was manually/automatically checked for the required table structure, base inline styles, exactly two media queries (600px and 480px), and absence of JavaScript, external CSS, Flexbox, and Grid. The file is below the 100KB limit.

## Contrast spot checks

Calculated contrast ratios for the principal text combinations: navy `#132D47` on white `#FFFFFF` is **14.1:1**; body `#263E52` on white is **11.1:1**; teal `#127E81` on white is **4.9:1**; white on teal is **4.9:1**; white on navy is **14.1:1**; light footer copy `#C9D8DF` on navy is **9.6:1**. These exceed WCAG AA minimums for normal text.

## Email-client results and limitations

Gmail web, Gmail mobile, Outlook desktop, Outlook web, and Apple Mail are **NOT_TESTED** because those clients were not available in this environment. Firefox and Edge browser tests are also **NOT_TESTED**. Chromium evidence is not represented as email-client compatibility evidence.

The provided link register specifies local file-based destinations for this assignment. The link register specifies canonical `LANDING_PAGE/` destinations (e.g. `LANDING_PAGE/strategy.html`), which newsletter.html targets directly, and the deliverable bundle includes both `LANDING_PAGE/` and `LANDING PAGE/` folders for maximum local review compatibility. Before campaign deployment, substitute final HTTPS URLs for all local hrefs and host the images at HTTPS URLs that recipients can access. Relative local paths are suitable for this supplied test package, not general email delivery.

## Remaining issues

No known markup, local image, or local-link blockers were observed in Chromium. The six included local landing pages now use a responsive, branded layout; each was opened at 375px and checked for a visible heading and horizontal overflow. Real-client checks remain outstanding. The provided secondary CTA points to the same resources landing page specified by the register for the advisory guide. No Google Drive folder was created or shared: this sandbox has no authenticated Google Drive credentials, and the assignment does not identify the authorized reviewer's email/account.
