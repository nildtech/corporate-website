# Nild — Static business website

A multi-page, responsive static website for Nild, an offensive-security services business. Built with plain HTML, CSS, and vanilla JavaScript. No backend, build step, package manager, or server-side dependency is required.

## Pages and features

- `index.html` — main business landing page, six service areas, VMaaS coming soon, pricing upon request, contact details.
- `methodology.html` — assessment lifecycle, rules of engagement, validation, reporting, and remediation support.
- `llm-security.html` — dedicated LLM application security page covering prompt injection, sensitive data exposure, tool use, output handling, retrieval systems, and resilience.
- `case-studies.html` — illustrative assessment use cases. These are explicitly identified as scenarios, not completed client engagements or claims of client results.
- `styles.css` — shared purple-accented visual design and responsive layouts.
- `script.js` — mobile navigation and dynamic copyright year.
- `assets/favicon.svg` — site icon.

## Before publishing

1. Open `index.html`.
2. Replace both instances of `YOUR_EMAIL_HERE` with the business contact email address.
3. Review the service descriptions and update them to reflect the exact services and scope Nild offers.
4. Optionally replace the Google Fonts import with locally hosted fonts if you prefer not to depend on a third-party font service.

No client count, testimonials, logos, or unverified client results are displayed.

## Publish with GitHub Pages Free

1. Create a GitHub repository, for example `nild-site`.
2. Upload the contents of this folder to the repository root. Keep all four HTML/CSS/JS files and the `assets` folder together; `index.html` must be at the root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. GitHub Pages will publish the site. The published URL will appear in the Pages settings.

A custom domain can be connected later in Pages settings. This project uses only static files and is suitable for GitHub Pages Free.

## Contact behavior

The contact link opens the visitor's configured email application via `mailto:`. It does not collect or store form submissions. If you later want a contact form, use a third-party form service; GitHub Pages itself does not run server-side form handlers.

## Security and accuracy notes

- All security testing must be explicitly authorized in writing and conducted within agreed rules of engagement.
- The use-case page contains illustrative scenarios, not actual client case studies.
- VMaaS is described as planned / coming soon.
- Pricing is provided upon request.
