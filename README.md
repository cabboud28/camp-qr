# Camp QR — GitHub Pages edition

## Publish (no build required)

1. Extract this ZIP. Create a public personal repository on GitHub (such as camp-qr).
2. In your repository click **Add file > Upload files**. Upload the contents of the extracted ZIP, including the assets folder and root index.html, content.json, and favicon.svg. Do not upload the ZIP itself or a nested parent folder. If asked, commit to the main branch.
3. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select **main**, choose **/ (root)**, then click **Save**.
4. Wait for the deployment to finish and open the URL GitHub shows (typically https://YOUR-USERNAME.github.io/camp-qr/). Confirm it loads in an incognito window.
5. Append **?qr=1** to the published URL to open the included QR generator. Generate and download the QR, then test it with your phone. The QR should contain the homepage URL only, not the QR generator's query parameter. Keep your site URL unchanged.

GitHub Pages is free for public repositories. No Vercel account, npm, database, or build step is needed. The contents of the repository are public; do not include private information.

## Edit the message after camp

Open **content.json** at the repository root, click Edit, change the text or button links, and commit to main. GitHub Pages will redeploy.

Example (replace the link with your real Google Forms responder link):

```json
{
  "current": {
    "campName": "Our Camp",
    "title": "Thank you for joining us!",
    "message": "We would love to hear your feedback.",
    "buttons": [
      {
        "label": "Evaluate the camp",
        "url": "https://forms.gle/REPLACE_WITH_YOUR_REAL_LINK"
      }
    ]
  },
  "scheduled": []
}
```

To remove the button use an empty array: "buttons": []. The original QR code still works after changes, provided the site remains published at the same URL.

Optional scheduled changes: add objects of the form {"publishAt":"2027-01-03T10:00:00+02:00","content":{ ... complete page content ... }} to the scheduled array. Dates must include an explicit timezone offset. The site uses the visitor's device clock, and all scheduled content is visible in the public JSON file. For a confidential link, use the manual edit instead. Clear outdated scheduled entries when editing current content manually.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
