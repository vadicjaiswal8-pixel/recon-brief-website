# Website connected to Recon CRM (not deployed)

## Changed files (3)
1. `contact.html`: the inline form script is replaced by the CRM script (sends to the CRM, and to Web3Forms as a safety net; thank-you when either accepts). The form markup, ids, field names, styling and the hidden `botcheck` box are untouched. The privacy text in `#zf-ptxt` is replaced by the CRM team's section 1 wording; the Privacy Policy link and the "will not be sold" line are kept.
2. `script.js`: the 10-line UTM capture snippet is added at the very top.
3. `trust-and-privacy.html`: the "Website enquiries" paragraph (section 2 of the draft) is added in the existing "If you contact us" section, using the page's own `<p><strong>…:</strong>` style.

Not changed: `vercel.json` (there is no Content-Security-Policy and no header rules, so nothing to allow-list), the Web3Forms key (placeholder `PASTE_YOUR_WEB3FORMS_ACCESS_KEY_HERE` is still there), `package.json`, `build.mjs`, every other page.

## Build and tests
- `npm run build`: passes (12 sitemap pages).
- `npm run dev`: `/contact` and `/contact.html` both respond 200. The only console messages are network errors for the CRM not running on localhost:3000 and one blocked external resource in the sandbox; no script errors.
- 22 browser checks against a simulated CRM and Web3Forms: all pass.

## Things to know before going live
- The consent text stored with each enquiry is cut at 500 characters. With the new wording it ends mid-sentence ("...You can unsubscribe from our emails a"). Raise `.slice(0, 500)` in `consentText()` to about 900 (and check the CRM accepts that length).
- The Trust page's first paragraph in "If you contact us" is out of date: it still says we ask for "name, work email, subject, enquiry type and message". The form now asks for name, email, company or institution, phone and message.
- Every visit to `/contact` pings the CRM to wake it, including search-engine bots. That uses the free Render hours.
- If the first CRM request times out after the CRM already saved it, the retry can create a duplicate enquiry. The CRM should ignore a repeat from the same email and message within a few minutes.
- Vercel preview URLs are not in the CRM's allowed origins, so on previews only the Web3Forms path works.
