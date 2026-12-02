# Slip Matcher

Checks handwritten receiving sheets against ERP delivery-slip PDFs and shows only the differences
(codes, quantities, line counts). Runs entirely in the browser. No server, no cost to host.

## Use
1. Add the delivery slip PDF(s).
2. Optional: choose sheet photos and press **Read photos**. An AI model turns the handwriting into lines.
   Uses your own API key, stored only in this browser. Google Gemini has a free tier; Claude is paid per photo.
3. Review the lines, then press **Check match**.

You can also skip the AI step and type lines like `4020-25 6`.

## Put it online for free (GitHub Pages)
1. Create a new public repository on GitHub, for example `slip-matcher`.
2. Upload these files (index.html, README.md and the `.github` folder).
3. Repository **Settings > Pages > Source: GitHub Actions**.
4. After the workflow finishes, the site is at `https://YOUR-NAME.github.io/slip-matcher/`.

## Use on a desktop
Open the GitHub Pages link in Chrome or Edge and choose **Install app** in the address bar,
or just double-click `index.html` (needs internet for the PDF reader library).

## Notes
- API keys stay in this browser's local storage. Never commit a key to the repository.
- If the AI model name stops working, type a current model name in the Model box.
