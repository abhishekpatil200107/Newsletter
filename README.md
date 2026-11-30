# The Advisory Edit — December 2026

Responsive, email-compatible HTML newsletter for Suresh Kumar Business Advisory. The template uses nested presentation tables, inline base styles, and embedded responsive media queries at 600px and 480px. It contains the supplied hero and three resource sections, closing copy, both requested CTAs, and footer details.

## Files and preview

Open `newsletter.html` in a browser to preview. Keep the `optimized_images/` and `LANDING_PAGE/` folders beside it: image paths and local CTA destinations are relative to the newsletter file. The email links use the canonical `LANDING_PAGE/` folder matching `LINK_REGISTER.csv`; both `LANDING_PAGE/` and `LANDING PAGE/` folders are included for seamless compatibility across local testing environments. The supplied landing-page routes are included as clear, responsive review pages so all local destinations can be opened during review. `EVIDENCE/` contains full-page Chromium screenshots at 375px, 480px, 600px, and 1200px viewport widths.

## Structure and assets

The outer 100%-width presentation table centers a 600px-max email table. The newsletter table contains the brand header, navy hero, intro, three pale resource cards, closing call-to-action area, and navy footer. Content images are `brand_logo.png`, `hero_advisory.png`, `resource_strategy.png`, `resource_operations.png`, and `resource_growth.png`, all in `optimized_images/` with meaningful alt text. PNG assets were re-saved losslessly with PNG optimization; original dimensions and appearance were preserved.

## Email deployment notes

The supplied link register uses relative file destinations and works with the included local landing pages. Before sending a real campaign, replace every local landing-page destination with its final HTTPS URL and host all image assets on HTTPS-accessible storage. The relative image URLs in this preview are not a production-hosted email asset solution. Gmail, Outlook, and Apple Mail were not available for direct testing; see the compatibility matrix and technical report.
