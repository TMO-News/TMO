# The Daily Fabrication — Chrome HTML Version

Open `index.html` in Google Chrome.

On macOS:

```sh
open -a "Google Chrome" index.html
```

On Windows, double-click `index.html`, or right-click it and choose **Open with → Google Chrome**.

No Node.js, npm, AI Studio, internet server, Gemini API key, or build step is required. The app is a production-built single-file HTML page; its CSS, JavaScript, and article images are inlined.

Keep the `index.html` file with the `games/` and `assets/` folders if you want the hidden press-room arcade's extra games to work. The main newspaper app works from `index.html` alone.

Some web-font styling uses Google Fonts when an internet connection is available; ordinary system fonts are used when it is not.

Open `index.html`, click the **The Metro Chronicle** logo three times quickly to open the hidden press-room arcade.

Saved reader stories, recommendations, and arcade scores are stored in Chrome's local browser storage. Opening the file through Chrome is enough; no server is needed for the main app. Some Chrome privacy settings can block storage for pages opened with `file://`, but the page still opens and the app handles storage errors.
