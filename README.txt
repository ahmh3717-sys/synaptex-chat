Synaptex - Netlify deploy (secure Gemini key)
============================================

What this package contains:
- index.html   (modified: client now calls '/.netlify/functions/gemini')
- netlify/functions/gemini.js  (Netlify serverless function that calls Gemini using an env var)
- README.txt   (this file)

Steps to deploy on Netlify (simple and safe):
1. Do NOT put your Gemini key inside index.html. This project already removed it.
2. Zip/upload the entire folder 'synaptex_netlify' to Netlify drop:
   - Go to https://app.netlify.com/drop
   - Drag and drop the entire folder 'synaptex_netlify' (not just index.html)
   - Netlify will build and deploy, and give you a temporary site name.

3. Set the environment variable GEMINI_KEY on Netlify:
   - Go to your Site -> Site settings -> Build & deploy -> Environment -> Environment variables (or directly "Environment" panel)
   - Add a variable:
     Name: GEMINI_KEY
     Value: <your Gemini API key from Google Cloud>
   - Save.

4. Re-deploy (trigger a redeploy) or upload again if needed. Netlify Functions will be available at:
   /.netlify/functions/gemini

5. Test your site. Open the site URL and try sending a message from the chat.
   The client will POST to the serverless function which will call Gemini using GEMINI_KEY.

Security notes:
- The Gemini key is stored only in Netlify environment variables. It will not appear in the client-side code.
- If you ever suspect the key is leaked, rotate it from Google Cloud Console and update GEMINI_KEY in Netlify.

Troubleshooting:
- If you see a 500 error and message "GEMINI_KEY not set", check step 3.
- Netlify Functions use Node environment. The provided gemini.js uses 'node-fetch' import which Netlify supports in modern runtimes.
- If a function fails, check the Function logs in Netlify (Site -> Functions -> Logs).

Good luck! If you want, I can:
- Provide a GitHub repo-ready version (with netlify.toml) instead.
- Walk you step-by-step through uploading and setting the env var.
