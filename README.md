# Stokes Memorial School Static Website

This is a static GitHub Pages-ready replacement for the current Wix website.

Open `index.html` locally, or publish this folder to GitHub Pages.

Notes:
- Page names/slugs mirror the current Wix pages.
- About, Academics, Admissions/Fee Structure, Contact, Salary Structure, Staff, and Mandatory Disclosures have been rebuilt from the rendered live Wix content.
- The CBSE hub has been simplified so it links directly to Salary Structure, Staff, and Mandatory Disclosures.
- Mandatory Disclosure Google Drive links are preserved in `script.js` and should be treated as compliance-critical.
- The contact form uses FormSubmit and may require first-time email verification.
- Images are organized by page/section under `assets/images`.
- `CNAME`, `.nojekyll`, `robots.txt`, `sitemap.xml`, `404.html`, and `thank-you.html` are included for GitHub Pages deployment.

Deployment:
1. Push the contents of this folder to the GitHub Pages repository.
2. Enable GitHub Pages from the repository settings.
3. Point the custom domain to GitHub Pages.
4. Keep the Wix site active until DNS and form submission are verified.
