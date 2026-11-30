# NetScope 0.1.0

A mobile-first network diagnostics web app designed to be published as a website and wrapped in an Android WebView APK.

## Files
- `index.html` — complete application UI and JavaScript.
- `manifest.webmanifest` — installable web-app metadata.
- `sw.js` — basic offline cache.

## Publish with GitHub Pages
1. Create a GitHub repository named `netscope`.
2. Upload all three files to the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for deployment. The URL will look like `https://YOUR-USERNAME.github.io/netscope/`.
7. Open that URL on your Android phone and enter it into your website-to-APK builder.

## Features
- Responsive dashboard and navigation
- Dark/light/system themes
- Browser connectivity status and Network Information API data where supported
- Browser-based reachability monitor
- Indicative HTTP download/upload speed test (requires working CORS-enabled endpoint)
- Public IP lookup and DNS-over-HTTPS lookup
- Local history and JSON export
- Basic PWA manifest and service worker

## Important browser / Android limitations
A website cannot access all Android network APIs. In particular, browser JavaScript cannot reliably enumerate Wi-Fi clients, perform raw ICMP ping, inspect all DNS settings, or scan arbitrary local IP ranges. Those functions require a separately developed native Android component with explicit permissions and user consent.

Speed tests use Cloudflare's public speed endpoint and can fail if a network, browser, or wrapper blocks cross-origin requests. Results are indicative, not a certified ISP measurement. IP and DNS queries contact third-party services. The app does not silently scan local networks.

For APK packaging, enable JavaScript and DOM storage in the wrapper. If the builder supports PWA/offline settings, enable them. Keep HTTPS enabled.
