
100-ENGLISH v3.5 — integrated Foxy bot (client-side)
---------------------------------------------------

What's inside:
- index.html
- style.css
- script.js
- img/ (place your Foxy images here)

How the Foxy bot works now:
- The bot runs locally in the browser (no server needed).
- It answers using simple rule-based responses (greetings, single-word translations from the 100-word list, simple fallback replies).
- Optional: if you later have a public server that proxies OpenAI (keeps API key secret), set API_URL in script.js to your endpoint (ending with /ask) and the frontend will call it instead of local replies.

To use:
1. Unzip this archive.
2. Put your images into img/ (recommended names):
   - foxy_main.png
   - foxy_like.png
   - foxy_headphones.png
   - foxy_fun.png
3. Open index.html in browser (desktop or mobile).
