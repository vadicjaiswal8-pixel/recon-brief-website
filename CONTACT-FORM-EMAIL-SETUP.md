# Contact form: enquiries arrive by email

The contact form no longer uses Zoho. When someone sends the form, their details are emailed to support@reconbrief.in through Web3Forms (a free form-to-email service). Nothing else is needed: no server, no CRM, no passwords.

## One-time setup (about 3 minutes)
1. Go to https://web3forms.com, type support@reconbrief.in and create an access key. The key arrives by email.
2. Open `contact.html` and find `PASTE_YOUR_WEB3FORMS_ACCESS_KEY_HERE` (it appears once). Replace it with your key. The key is safe to be public; it only forwards to your inbox.
3. Upload to GitHub as usual. Vercel deploys it.
4. Send one enquiry yourself and check the inbox (and spam folder).

Until the key is added, the form shows "This form is not connected to email yet" and offers an email link, and it never claims success.

## What the visitor sees
- Full Name, Email and Company / Institution are required; Phone and Message are optional; the Privacy Policy tick is required.
- "Thank you. Your enquiry has been received." appears only after Web3Forms confirms it sent the email.
- If sending fails, the visitor sees an error, keeps what they typed, and gets an "Email support@reconbrief.in" button with their details filled in.
- The button locks while sending and after success, so an enquiry cannot be sent twice by accident. A hidden spam trap blocks most bots.

## Good to know
- Free plan: 250 enquiries a month. If you ever need more, upgrade, or switch the address in `contact.html` to another form service.
- Each enquiry email includes name, email, company, phone, message, the page it came from, and a line recording the privacy agreement and the time.
- The form text now says enquiries are delivered by email through a form-delivery service. Please also mention Web3Forms as a service provider on the Trust & Privacy page when you next update it.
- Not tested against the live service (it needs your key). Tested here with a simulated Web3Forms: validation, success, failure, network error, double click, spam trap and the not-connected state.
